# 16. Stock Doom: what REMA changed in Doom itself

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** if you load an ordinary mod or an ordinary map, what is different, and is any of it wrong?

**Checked:** every line of UZDoom's own code that REMA took out or altered in moving, shooting, monsters, items, the player, weapons, level flow, saving and the engine's own scripts (277 files; the added lines
belong mostly to the other reports). **Run:** 16 small test mods to see which ones start, and two more that measured things, on the rig's engine, on your `doom2.wad`, flat screen. **Not checked:** stock UZDoom was read, not run, so "stock does X" is from its source. No big public mod except Brutal Doom was loaded.

**Short names:** `p_mobj.cpp`, `p_map.cpp`, `p_enemy.cpp`, `p_pspr.cpp`, `p_actionfunctions.cpp`, `p_trace.cpp`, `p_acs.cpp`, `p_local.h` and `actor.h` are in `src/playsim/`. `g_game.cpp`, `d_main.cpp` and `d_voice.cpp` are in `src/`. `hw_vrmodes.cpp` is in
`src/common/rendering/hwrenderer/data/`. `doombase.zs`, `events.zs`, `mapdata.zs`, `actors/actor.zs`, `actors/player/player.zs` and `actors/inventory/weapons.zs` are in `wadsrc/static/zscript/`.

---

## In plain words

1. **Doom is still Doom.** Maps load the same, monsters think the same, and old mods start. Brutal Doom runs.
2. But six things changed for everybody that look like accidents.
3. **You walk and run at three quarters of Doom's speed.** In VR and flat. Doom's number is 25. REMA's default is 19. Long running jumps on old maps may not be possible.
4. **Smoke that rises slowly from the floor never rises.** And a fireball skimming the floor blows up early. A VR fix for the player's feet was given to every object in the game.
5. **Some mods will not start at all.** If a mod has its own function called `Wake`, `Sleep` or `Grunt`, REMA refuses it. Those are ordinary names.
6. **Gun recoil that pushes you back does nothing,** in VR and flat, and never online. The switch for it is in the VR weapon options, and starts off.
7. **Some gun animations will move the wrong picture** on mods built from layers.
8. A rocket's launch sound no longer stops when the rocket blows up.
9. The Eternity and Selaco changes stay asleep on normal maps. I checked each one.
10. The good news is in the extras: real slow motion, shots you can dodge, hit boxes that follow your body. They are there, off, and nothing uses them yet outside the boxing kit.

---

## 1. The six accidents

| | What you would notice | On whom | Seen? | Fix list |
|---|---|---|---|---|
| 1.1 | Walk and run at 76% of Doom | Everybody | **Seen** | 38 |
| 1.2 | Slow smoke stuck to the floor, low shots blow up early | Everything in the game | **Seen** | 39 |
| 1.3 | A mod refuses to start | Mods with their own `Wake`, `Sleep`, `Grunt`, `PreSave`, or a class called `CheatMenu` | **Seen** | 40 |
| 1.4 | Recoil does not push you | Every player | **Seen** | 41 |
| 1.5 | Layered guns animate wrongly | Mods that move the gun from a layer | **Seen** | 42 |
| 1.6 | Launch sounds overlap the bang | Everybody | Read only | 43 |

### 1.1 Speed

Doom's own numbers are 25 to walk and 50 to run, written `0x19` and `0x32` (`wadsrc/static/mapinfo/mindefaults.txt:39`). REMA multiplies them by `vr_move_speed` over 25, and `vr_move_speed` starts at **19** (`hw_vrmodes.cpp:1180`, `g_game.cpp:485-498`).
`0x19` is 25. Somebody very likely read it as 19.

**Measured, flat screen:** the engine asks for 19 and 38, not 25 and 50. It is the same number for a keyboard, a pad and a VR stick. It is safe online: each player just asks for less.

It may be what you want in a headset, where slower is kinder. Then it should be the VR number only. "Walk speed" is in the VR menu, up to 50.

### 1.2 Two units off the floor

To keep a room-scale player's feet planted, "standing on the floor" became "within 2 units of the floor". Five tests got it (`p_mobj.cpp:3044`, `p_mobj.cpp:3232`, `p_mobj.cpp:3275`, `p_mobj.cpp:3287`, `p_mobj.cpp:3593`). One asks whether the thing is a player. The four that matter do not. **Measured:**

| Test | Stock (from its source) | REMA |
|---|---|---|
| Something rising 1 unit a tic, started on the floor, after 10 tics | About 10 up | **0. It never leaves** |
| The same, started 3 units up | About 13 | 13 |
| A bullet puff on the floor | Rises | **Stays at 0** |
| A plasma ball fired level, 1.5 units above the floor | Flies on | **Blows up at once** |
| The same, 6 units up | Flies on | Flies on |

Blood, smoke, embers and sparks from any mod are the things to look at. Slow bouncing things will also settle early. **Fix:** ask for a player first. The three matching tests in the player's own script (`actors/player/player.zs:783`, `actors/player/player.zs:812`, `actors/player/player.zs:1444`) are right as they are.

### 1.3 Names that belong to mods

If a mod's monster has its own `void Wake()`, REMA reads it as a broken attempt to replace the engine's, and stops: `Function Wake attempts to override parent function without 'override' qualifier`. **Tried:**

| A mod that has | Result |
|---|---|
| `void Wake()` or `void Sleep(int t)` on an actor | **Refused** (`doombase.zs:297-299`) |
| `void Grunt()` on an actor | **Refused** (`actors/actor.zs:1489`) |
| `void PreSave()` on an event handler | **Refused** (`events.zs:252`) |
| A class called `CheatMenu` | **Refused** |
| A class called `Globals`, a struct called `ParticleData` | Starts |
| Its own `FireWeapon(State)`, `PickWeapon`, `PickNextWeapon`, written for stock | Starts |
| Its own fields called `Affect`, `RealTime` and so on | Starts |
| `A_StartSound`, `A_SpawnItemEx`, `A_WeaponOffset` called from anywhere | Starts |
| Old DECORATE weapons and monsters | Starts |

`Wake`, `Sleep` and `Grunt` came from Selaco. The cleanest way out is one rule in the script reader: a mod's function that clashes with one of REMA's **own** additions is the mod's, with a warning.
There are about 70 new names of this kind in all, but most start with `OnVR` or `RS_` or belong to REMA's own menus.

### 1.4 Recoil

`A_Recoil` pushes whoever fires. REMA returns before doing anything when a player calls it, unless `vr_recoil` is on, and never online (`p_actionfunctions.cpp:1274-1285`). `vr_recoil` starts off (`p_actionfunctions.cpp:79`) and is in the VR weapon options (`wadsrc/static/menudef.txt:1800`). **Measured:** a push of 20 gives a speed of 0. The reason given is motion sickness,
which is fair in a headset. On a flat screen it breaks mods where a shotgun can lift you.

### 1.5 `A_WeaponOffset`

Stock always moves the gun. REMA moves the layer that asked, so an off-hand gun can move itself (`p_pspr.cpp:1364`). **Measured:** asked for 77 from a layer, stock moves the gun to 77. REMA leaves the gun at 32 and moves the layer. Asked from outside an animation, it does nothing at all. **Fix:** move the off-hand gun only when
the off-hand gun is asking. In VR the hands place the guns, so this shows on a flat screen most.

### 1.6 Launch sounds

Stock plays a shot's launch sound on the shot's "voice", and the bang replaces it. REMA plays it on another channel, on top of what is there (`p_mobj.cpp:8444`, `p_mobj.cpp:9137`, `p_local.h:573`). That was done so two guns do not cut each other off. The price: launch and bang overlap for every monster too, and a mod that silences its shot with `A_StopSound(CHAN_VOICE)` silences nothing.

## 2. Smaller differences

| What | Where | Matters? |
|---|---|---|
| The two "Doom" compatibility modes also switch on Doom's original dice | `d_main.cpp:992`, `d_main.cpp:1002` | No. It is what those modes are for |
| Online, a flat player always starts with a field of view of 90, whatever he set | `p_mobj.cpp:7032` | A little |
| Enter is no longer "use item" from the start | `wadsrc/static/engine/commonbinds.txt` | No |
| Being out of ammo can leave the empty gun in your hand | `actors/inventory/weapons.zs:1116` | Only if a mod asks |
| `SendNetworkEvent` tells you if it was refused | `events.zs` | A gain |
| Missing map scripts no longer print a line in the console | `p_acs.cpp` | A mapper may miss it |
| The flags `BFG` and `Explosive` have new numbers inside | `actors/inventory/weapons.zs` | No. Mods use the names |

## 3. Do Selaco's and Eternity's changes touch normal play?

| Change | Sits in | Asleep on a normal map because |
|---|---|---|
| Eternity portals in walls | Moving (`p_map.cpp`) | One yes/no per map, set only by such a map (`hasEEOneSidedPortals`) |
| Eternity sky walls | Shots (`p_mobj.cpp:2164`) | A mark only an Eternity map puts on a wall |
| Eternity item names in map scripts | `p_acs.cpp:1749-1753` | Returns at once unless a list of names is loaded |
| "Grunt" when you walk into a wall | `p_map.cpp` | Plays the same sound as before |
| Puffs that can react to a hit or a splash | `p_map.cpp` | Only for puffs that define it |
| Cover that blocks a line of fire | `p_actionfunctions.cpp:2410` | A server setting, off |
| Exact water crossing for shots | `p_trace.cpp:47` | A server setting, off |
| Walls that stop some things only | `p_map.cpp:2080` | Both numbers are 0 |

**Settled:** nothing in these alters a normal map. The one exception is `Grunt`'s name (§1.3).

## 4. The extras: new things Doom can do

All of these wait for a mod to ask. None was found in use in RS_Avatar, RS_Radiance or RS_Ballistics unless it says so.

| Feature | What it does | Netplay | Verdict |
|---|---|---|---|
| **World clock** (`Level.SetTimeScale`, `doombase.zs:2230-2257`) | True slow motion: the world steps less often and you do not. Doors, monsters and shots all stay correct. Poison, drowning and lava keep your own time | **SYNCED**, if every PC calls it. Its notes say how | **KEEP.** The best thing in this list for VR. Used by the boxing kit (**E**) only |
| **Shots you can dodge** (`TravellingShotType`, `actor.h:2863`) | A monster's instant bullet becomes a real one in flight | SYNCED | **KEEP** |
| **Body hit boxes** (`SetHurtVolume`, `actors/actor.zs:1032-1064`) | A shot must touch your real head or body, so leaning out of the way works | **Off online by itself** (`p_map.cpp:455`): each player's body size is their own | **KEEP** |
| **Hits on what you see** (`SweepDrawnShapes`) | A punch or blade is tested against the drawn monster | The engine falls back to the plain cylinder online | **KEEP** |
| **"A blow is coming"** (`DeclareStrike`) and **a monster's second brain** (`ChaseBrain`) | Fighters that block, slip and time you | SYNCED | With **E**, see `09` §1 |
| **Room light trim** (`SetLightTrim`, `mapdata.zs:760-775`) | Dims a room without losing its real level | SYNCED | **KEEP.** RS_Ballistics uses it |
| **Every missile in the air, listed** (`CollectMissiles`) | For bullet time and shields | SYNCED | **KEEP** |
| **Sleep** (`Sleep`, `Wake`) | A thing can switch itself off for a while | SYNCED | **KEEP**, with the names fixed |
| Hits that pass through, puffs that react, exact damage | Selaco's | SYNCED | With **O** |
| Event handlers told before and after a save, and when the skill changes | Selaco's | LOCAL | With **O**, harmless |
| **Voice chat** (`d_voice.cpp`) | Talk in a co-op game. Never part of the game's own data | LOCAL | **CORE.** See `05` |
| Unattended demo playback (`-benchdemo`), a mod's own data check, a log file every time | Tools | LOCAL | **KEEP** |

## 5. Leftovers

| Cut line | What | Size |
|---|---|---|
| **AK** | `wadsrc/static/zscript/actors/player/player_inventory.txt`: an old copy of the `.zs` beside it. Shipped in every build and read by nothing | 359 lines |
| **B** (Android) | `src/posix/nosdl/` belongs with it. Only the Android build files name it | 1,927 lines more |

Two kinds of evidence for each: no `#include` or build file outside `mobile/` names them, and stock does not have them.

## 6. What looks wrong, worst first

1. Some mods refuse to start (§1.3).
2. The 2-unit floor for everything (§1.2).
3. Three-quarter speed (§1.1).
4. `A_WeaponOffset` moves the wrong thing (§1.5).
5. Recoil does nothing on a flat screen (§1.4).
6. Launch sounds (§1.6).

**None of these can put a co-op game out of step.** Every PC makes the same mistake at the same moment. The two that read a setting (`vr_recoil`, `vr_move_speed`) are either off online or only change what your own controls ask for.

## 7. Not settled

| Question | What would settle it |
|---|---|
| Is 19 on purpose? | You know. If yes, make it the VR number only |
| Which popular mods have a `Wake`, `Sleep` or `Grunt`? | Search the ones you play. Brutal Doom does not |
| How different does blood and smoke look with §1.2 fixed? | The same Brutal Doom fight before and after |
