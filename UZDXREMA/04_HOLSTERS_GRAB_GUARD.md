# 04. Holsters, grabbing, punching and shields

**Engine:** REMA `main` at `1f598f452a`. **Question:** what can your hands do to the world, which of the overlapping
systems really runs, with and without RS_Avatar, and does each one stay the same on every machine in a netgame?

**How it was done.** Every engine file named here was opened and read, and RS_Avatar's own files were read for what they
use. A second reader went over it afterwards (`checks/04_check.md`). **Nothing here was run.** No build, no headset, no two-machine test.

**What counts.** This is a teardown of the engine. A part is protected if RS_Avatar needs it, netplay needs it, or
ordinary Doom mods would stop running without it. Whether one of the games uses a part was not checked and is not used as
a reason here, so a CUT? below may still need a fix in a game later.

**Short file names.** A name with no folder means: `p_*.cpp` in `src/playsim/`; `vk_openxrdevice.cpp` in
`src/common/rendering/vulkan/stereo3d/`; `hw_vrmodes.cpp` in `src/common/rendering/hwrenderer/data/`; `gear.zs` in
`rs_avatar/zscript/gear/`; `events.zs` in `wadsrc/static/zscript/`; `vmthunks.cpp` in `src/scripting/`.

Neighbours: how the hand is drawn and how guns are held is `03_HANDS.md`; the body frame the holsters hang on is
`02_BODY.md`; how hands travel in a netgame is `05` and `06`; RS_Avatar's own rules are `07_AVATAR_CONTRACT.md`.

---

## In plain words

1. **Holsters are a team effort.** The engine knows where each holster is on your body and when your hand is in it. Your
   avatar decides what goes in and comes out. Without the avatar there are no holsters.
2. **There are two "grab things" systems in the engine, and neither does anything today.** One pulls an item to your hand
   from across the room; your avatar switches it off. The other picks up and throws things near your hand; it only works
   on things a mod has marked, and nothing is marked.
3. Without your avatar, the pull-it-to-you one half runs. The engine picks an item out and then nothing comes. You would
   not see it happen. It is only wasted work.
4. **Any normal Doom mod gets three new things in VR, all switched on:** swing your hand to punch, push your hand into a
   switch or door to use it, and squeeze next to an item to take it. A player without a headset gets none of this.
5. **Pushing your hand toward any wall makes your guy grunt.** No button is needed. The hand has to move toward a wall that
   is about a forearm away or closer. Walking into a wall does not do it. Everyone online hears the grunt, and your
   controller buzzes as if you had pressed something. At most it happens about twice a second. This looks like a mistake.
6. **Squeezing to take an item also presses your weapon-switch button,** unless you have changed your buttons.
7. **Punching is strong, on purpose.** With a berserk pack, one fast swing can do up to 400 damage. Doom's own berserk punch
   tops out at 200. The feature list says "up to twice" the normal punch, so this is a choice to keep or change, not a bug.
   There is no menu switch for it.
8. The engine can hold up an invisible shield that stops bullets, fireballs and claws. It is well made. Your avatar does
   not use it, so nothing turns it on.
9. Online, all of this comes out the same for everyone, and the host's settings count. One small gap: someone joining
   mid-game can miss a raised shield for a moment.
10. **What could go:** the pull-it-to-you grab, the shield, a set of old switches from an earlier holster, two small helpers
    made for single games, and about 1,600 lines of test code that ship inside the game. The grab is tied to your avatar
    and to the gun-fitting room, so those have to change with it. Section 12 has the list.

---

## The table

| § | Feature | What it does | Who needs it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|---|
| 2 | Holster core (`p_vrgear`) | Where each spot is, which hand is in it, when a press counts | RS_Avatar | Yes, if a `VRGEAR` lump is loaded | SYNCED | Small: a few distance checks a tic | Old claim flags | CORE |
| 3 | Distance grab core (`p_vrgrab`) | Aim a palm, lock, flick, catch, throw | Nothing protected. RS_Avatar turns it off | **Yes without RS_Avatar**, with nobody to finish the job | SYNCED | A search round each open palm, with a sight check | Near grab, RS_Avatar `zscript/grab` | CUT? |
| 4 | VR toolkit: touch and swing events | Tells scripts a hand touched or hit something | Nothing protected | Yes | SYNCED | A small search round each hand every tic | - | KEEP, it carries the next four |
| 4 | Near grab and throw (`+VRGRABBABLE`) | Pick up and throw a marked thing | Nothing protected | Yes, but nothing is marked | SYNCED | None | Distance grab | CUT? or build on it |
| 5 | Punch by swinging (`vr_melee`) | A fast hand hurts what it hits | Works in any mod | **Yes** | SYNCED | None | The fist weapon | KEEP, decide the default |
| 6 | Hand use (`vr_hand_use`) | A hand presses switches and doors | Works in any mod | **Yes** | SYNCED | One line trace a tic while a hand moves | The use button | KEEP, fix §11 item 1 |
| 7 | Hand pickup (`vr_hand_pickup`) | Squeeze to take an item | Works in any mod | **Yes** | SYNCED | None | Walking over it | KEEP |
| 8 | Guard volumes (`p_guard`) | A disc that stops blows | Nothing protected | On, does nothing until a script raises one | SYNCED; not in the join snapshot | None without one | - | CUT? |
| 8 | `GuardPlate` in MODELDEF, `GetGuardPlate` | Reads the shield's shape off its model | Nothing protected | Yes | SYNCED (file data) | None | - | CUT? with the guard |
| 9 | Grip arbiter (`vk_openxrdevice.cpp`) | Decides what a squeeze means on this machine | RS_Avatar holsters, every mod's buttons | Yes | COMMAND (keys), LOCAL (labels) | None | The game-side owner checks | CORE, simplify |
| 9 | Old claim flags (`HolsterClaim*`, `HardpointClaim*`, `GrabClaim*`) | An earlier way for a script to claim a hand | Nothing protected | Always off | LOCAL | None | Holster core | CUT? |
| 10 | Script haptics (`VRHaptic*`) | A script buzzes a hand | RS_Avatar | Yes | LOCAL | None | `RSHaptics` | CORE |
| 10 | `RSHaptics`, `RSHapticsService` | A second way in to the same buzz | One game's pack, by its own header | When asked | LOCAL | None | `VRHaptic*` | MOVE OUT |
| 10 | Hand climbing (`HandClimbStep`) | How far to move a player who climbs by hand | One game, by its own comment | When asked | SYNCED | None | - | MOVE OUT |

The words are explained in `docs/teardown/README.md`.

---

## 1. Who owns a hand

Several things can want the same hand: a holster, a grab, a pickup, a switch, a menu, a gun being steadied. There are
**two separate referees**, and they do not talk to each other.

### 1.1 The order each tic

All of this is the same on every machine.

| Step | What | Cite |
|---|---|---|
| 1 | Hands are read from the command | `src/playsim/p_user.cpp:2170` |
| 2 | Aim is set from them | `p_user.cpp:2171` |
| 3 | The torso is placed | `p_user.cpp:2174` |
| 4 | **Holsters** decide | `p_user.cpp:2177` |
| 5 | **Distance grab** decides | `p_user.cpp:2184` |
| 6 | Laser targets | `p_user.cpp:2187` |
| 7 | After every player: **toolkit** (touch, near grab, pickup, use, punch) | `src/p_tick.cpp:1095` |
| 8 | Scripts' `WorldTick`: RS_Avatar acts on what the holsters queued | `src/p_tick.cpp:1100`, `rs_avatar/zscript/gear/gear.zs:835-870` |

Steps 4 and 5 also run in prediction and are rolled back. Step 7 never runs in prediction, so it can safely change the
world.

### 1.2 The game-side referee

| Wants the hand | Steps aside for | Does **not** check |
|---|---|---|
| Holster | A distance grab that is flying or holding something (`src/playsim/p_vrgear.cpp:543-546`) | What the near grab holds |
| Distance grab | A hand inside a holster; a hand with a gun (`src/playsim/p_vrgrab.cpp:924-930`, `p_vrgrab.cpp:759`) | What the near grab holds |
| Near grab | Both of the above, and a hand with a gun (`src/playsim/p_vrtoolkit.cpp:519-524`) | - |
| **Hand pickup** | Only a near grab made on the same squeeze (`p_vrtoolkit.cpp:539-547`) | Holster, distance grab, the gun in the hand |
| **Hand use** | Same, and only for the squeeze half (`p_vrtoolkit.cpp:552-569`) | Holster, distance grab, the gun in the hand |
| Punch | Its own 8-tic pause (`p_vrtoolkit.cpp:338`, `p_vrtoolkit.cpp:70`) | Everything else |

So a squeeze inside a chest holster while you lean over an ammo box can draw the gun *and* take the box.

### 1.3 The controller-side referee

This runs on your own machine, every frame, before the command is built. It gives each squeeze one meaning
(`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:4893-5070`), first match wins:

| Order | Meaning | When | What happens to the grip's key |
|---|---|---|---|
| 1 | Holster | The squeeze began inside a holster spot (`vk_openxrdevice.cpp:4954-4962`) | **Held back** (`vk_openxrdevice.cpp:5873`), while `vr_holster_grip_owns` is on |
| 2 | Hardpoint | A script set `HardpointClaim*`. Nobody does | Sent; trigger and pad are taken |
| 3 | Object | A script claims the hand holds something (`GripClaim*`, `GrabClaim*`) | Sent |
| 4 | Shift layer | Main hand, `vr_secondary_button_mappings` on | Sent as one tap on release, however long it was held, if no other button on that hand joined in (`vk_openxrdevice.cpp:4973-4996`, `:5852-5867`) |
| 5 | Steadying | Off hand, with a forend or foregrip claim | **Sent** |
| 6 | Plain | Anything else | Sent |

Two gaps follow:

- It only runs when **both** hands are tracked (`vk_openxrdevice.cpp:4847`). With one controller asleep or lost behind your back, no new
  squeeze is given a meaning, so the holster can still draw the gun but the grip's key goes out as well. The code says the
  limit is on purpose for now (`vk_openxrdevice.cpp:5133-5137`).
- The grip's key is only held back for holsters. Steadying a gun, taking an item, and using a switch all send it too. The
  default for that key is previous or next weapon (`wadsrc/static/engine/vr/commonbinds.txt:24-25`). With the main grip held,
  the off grip sends D-pad up instead (`vk_openxrdevice.cpp:1626`, `:5874-5875`), which is the automap (`commonbinds.txt:29`).

In a menu that uses the hand pointer, the main hand's trigger and grip are left out of the command, so clicking it does
not fire or grab (`vk_openxrdevice.cpp:9097-9113`). Other menus are not masked.

---

## 2. Holsters

### The engine's half (`src/playsim/p_vrgear.cpp`)

The spots come from the `VRGEAR` lump. None ships with the engine, so **no RS_Avatar means no holsters**: the whole tick
stops at "no spots" (`p_vrgear.cpp:511`). RS_Avatar's lump has eight: two hips, two chest, two shoulders, grenades and an ammo pouch
(`rs_avatar/VRGEAR.txt`).

Each spot is a ball hung on the synced torso, with a separate place when seated. Each tic:

| Rule | Value | Cite |
|---|---|---|
| Ball size | The lump's radius × your body scale × your `vr_holster_reach` (0.5 to 2) | `p_vrgear.cpp:381`, `src/playsim/p_vrtorso.cpp:188` |
| Inside several | One the hand can use wins, then the nearest | `p_vrgear.cpp:609-618` |
| Press | Grip or Use, after the hand has been there 3 tics. A gun pushed at a full holster acts at once | `p_vrgear.cpp:55`, `p_vrgear.cpp:670-694` |
| Free a holster | Hold an empty hand in its own empty holster for 35 tics | `p_vrgear.cpp:56`, `p_vrgear.cpp:656-668` |
| Behind the shoulder | A hand the cameras lose keeps its spot for a few tics | `p_vrgear.cpp:621-628` |
| Pouch | Leans up to a few centimetres toward the off hand | `p_vrgear.cpp:549-579` |
| Left-handed | Known per player, so sides swap for the right person | `p_vrgear.cpp:377-379` |

The core only says "this hand pressed this spot". It never touches your inventory. It keeps the record of what was put
where, because that has to be saved.

### RS_Avatar's half (`rs_avatar/zscript/gear/gear.zs`, 909 lines)

`RAG_Rules` takes the presses off the queue in `WorldTick` and does the work: swap the weapon, remember whose holster it
is, post a result (`gear.zs:835-870`). `RAG_Look` (991 lines) draws rings and stored guns and plays the feel and sound, on your
machine only. Both are registered in `rs_avatar/MAPINFO.txt`. A small service answers other mods' "is the hand in the
pouch?" (`gear.zs:883`).

### In a netgame

SYNCED. Every input is the command, the synced torso or the lump. No setting is read except `vr_holster_reach`, which
each player sends. The state is saved, rolled back and copied to someone who joins late (`src/playsim/p_vrgear.cpp:934`).

### What is in the file

2,371 lines. Lines 1028 to 2371 are two desk tests, `vr_gear_selftest` (`p_vrgear.cpp:1043`) and `vr_gear_play` (`p_vrgear.cpp:1837`). The
holster core itself is about 1,030 lines.

---

## 3. The distance grab

`src/playsim/p_vrgrab.cpp`, 1,399 lines. Hold a palm out at something, wait for the lock, flick, and it should fly to you.

| Stage | What the engine does |
|---|---|
| Aim | Finds the best thing in a 12-degree cone up to 512 units away, with a clear line of sight (`p_vrgrab.cpp:674-702`) |
| Lock | After 10 tics on the same thing (`p_vrgrab.cpp:783-787`) |
| Pull | The palm turns back with a flick: it **queues** "pull" (`p_vrgrab.cpp:799-808`) |
| Catch, hold, throw | Watches the thing arrive, then queues "catch", "drop" or "release" (`p_vrgrab.cpp:817-872`) |

It never moves anything. A script must take the queue and do the flying.

### Who runs it

| Setup | What happens |
|---|---|
| **With RS_Avatar** | `rs_avatar/VRGRAB.txt:79-80` clears the rules and leaves one "deny". No thing is ever a candidate, so the hand never locks (`src/playsim/p_vrgrab.cpp:343-367`). RS_Avatar's own flying code, `zscript/grab/` (931 lines), is compiled but its handlers are not registered (`rs_avatar/MAPINFO.txt`) |
| **Without RS_Avatar** | The engine's built-in rules apply: ammo, weapons, health, armor, keys, barrels (`p_vrgrab.cpp:162-192`). A palm held out locks and pulls. Nobody takes the queue, so nothing moves and nothing is drawn: the player cannot tell. After 50 tics it gives up (`p_vrgrab.cpp:841`) |

The note in `rs_avatar/VRGRAB.txt:75-78` says why: "The owner wants RSQ DistanceGrab itself, which runs as its own pk3."
That pk3 is a separate mod and does not need this core.

**Only one part of this file is needed:** `VRGrab_Mass` and the `MASSDEF` lump (`p_vrgrab.cpp:251-272`, `p_vrgrab.cpp:379-397`). Punching reads a
gun's weight through it (`src/playsim/p_vrtoolkit.cpp:352`).

**Netplay:** SYNCED, saved and rolled back (`p_vrgrab.cpp:1075`). It assumes the main hand is the right hand (`p_vrgrab.cpp:606-618`); its own
comment says the gate is not affected.

---

## 4. The VR toolkit

`src/playsim/p_vrtoolkit.cpp`, 753 lines, for each hand of each player with tracked hands. It is one tick that does five
jobs: touch events, near grab, pickup, use, and punching. `vr_toolkit 0` turns off all five.

| Job | Rule | Cite |
|---|---|---|
| Hand speed | Measured against your own body, so running and turning are not hand speed | `p_vrtoolkit.cpp:302-331` |
| Touch | Within 4 units of a thing; ends past 8; four things at most | `p_vrtoolkit.cpp:57-58`, `p_vrtoolkit.cpp:445-494` |
| Near grab | An empty hand squeezes within 6 units of a `+VRGRABBABLE` thing. It is carried, weightless | `p_vrtoolkit.cpp:519-536` |
| Throw | Opening the hand gives the thing the hand's speed plus yours | `p_vrtoolkit.cpp:496-506` |
| Swing | A hand over 3 units a tic passes through a thing: one event per thing per swing | `p_vrtoolkit.cpp:571-587` |

Nothing in the engine's own actors, or in RS_Avatar, has `+VRGRABBABLE` or listens to any of these events. The flag is
new in REMA, so no older mod can have it either.

"Empty hand" means no weapon, or a class on the `VRGEAR` lump's `emptyhand` list. With no lump the list is just `Fist`
(`src/playsim/p_vrgear.cpp:275`). In a mod whose fist is not made from Doom's `Fist`, your hand never counts as empty:
near grab will not work, and a punch counts as hitting with a gun.

**Netplay:** SYNCED. It reads only the synced hands and host-shared settings, runs once a tic after all players, never in
prediction, and is saved (`p_vrtoolkit.cpp:683`). A two-machine test exists, `tools/vrtoolkit_test/run.sh`; it was not run for this.

---

## 5. Punching by swinging (`vr_melee`, on)

`src/playsim/p_vrtoolkit.cpp:336-361`. A hand moving at 3.5 units a tic or more (about 3.6 m/s) that hits something
shootable does damage. Eight tics must pass before the same hand can hit again.

| Hand | Damage |
|---|---|
| Fist | Doom's fist roll, 2 to 20, times 1 to 2 for speed: **2 to 40** |
| Fist with berserk | That times 10: **up to 400** |
| Holding a gun | The fist roll, times speed, times up to 3 for the gun's weight: **up to 120** |

So it is a stronger fist than Doom's, free, with no ammo and no weapon change, in every mod. `docs/FEATURES.md:150` says so:
"up to twice that for a faster swing, berserk x10 for a punch". It also hits:

- **Barrels.** They are shootable.
- **Other players.** A friend is a target like any other; the game's team-damage setting then applies
  (`src/playsim/p_interaction.cpp:1361`).
- **Friendly monsters.** Nothing excludes them.

Mods that give monsters special rules by damage type will see the type `Melee`.

---

## 6. Hand use (`vr_hand_use`, on)

`src/playsim/p_vrtoolkit.cpp:550-569`. Two ways to press:

- **Push:** the hand moves across the floor plan at 1 unit a tic (about 1 m/s) or more, measured against your own body, so
  walking does not count (`p_vrtoolkit.cpp:68`, `:302-331`). A line is traced from where the hand was to 12 units past where
  it is, about 35 cm. **No button is needed.**
- **Squeeze:** close the grip with something usable within 12 units ahead.

It then follows the same rules as the use button (`P_UseLinesFrom`, `src/playsim/p_map.cpp:8522`). That includes exit
switches, doors, and any thing with a `Used` function. The trace is flat: your hand's height is not asked for. A press
sets a 20-tic pause for that hand (`p_vrtoolkit.cpp:69`). None of this runs for a player with no tracked hands.

Because the rules are the use button's, a plain wall counts as "used, and failed". See §11, item 1.

## 7. Hand pickup (`vr_hand_pickup`, on)

`src/playsim/p_vrtoolkit.cpp:539-547`. Squeeze within 6 units of an item and it runs the item's normal pickup, so any
mod's items work, and their own rules about "you already have full health" still hold. Walking over things still works.

### What an ordinary Doom mod gets without RS_Avatar

| Thing | In VR | On a flat screen |
|---|---|---|
| Punch by swinging | Yes | No |
| Press switches by hand | Yes | No |
| Squeeze to pick up | Yes | No |
| Holsters | No | No |
| Distance grab | Locks, then nothing | No |
| Near grab and throw | Only if the mod marks things | No |
| Shield | Only if the mod asks | Works too, if a mod raises one |

A flat player is untouched because every job needs a tracked hand in his command (`src/playsim/p_vrtoolkit.cpp:372`).
In a mixed game the host's settings apply to every VR player in it.

---

## 8. Shields (`src/playsim/p_guard.cpp`, 884 lines)

A script says each tic "this hand holds a disc here, facing this way, this big" (`SetGuardVolume`, `p_guard.cpp:338`, `p_guard.cpp:830`). While
it is fresh, no older than 4 tics (`p_guard.cpp:59`), the engine asks it at the moment a blow lands.

| Attack | What the disc does | Cite |
|---|---|---|
| Missile | Stopped at the disc and exploded there. If it only clips the edge it glances off | `src/playsim/p_map.cpp:2985-3095` |
| Missile, `vr_guard_deflect` on | Sent back, and now it is yours | same |
| Bullet | The spark is on the shield, not on you | `src/playsim/p_map.cpp:7185-7219` |
| Claw, or anything else | Damage cancelled | `src/playsim/p_interaction.cpp:1679` |
| The attacker | Flinches, if it can see you, at any distance | `src/playsim/p_guard.cpp:714-719` |
| Your own rocket, and damage a script marks as forced | Not stopped | `p_guard.cpp:481-487` |
| Crusher | Not stopped, because a crusher has no attacker to place in front of the disc | `src/playsim/p_map.cpp:9275`, by reading |
| Telefrag | **Meant** to get through; the code does not guarantee it. The comment says forced damage covers it (`p_guard.cpp:477-480`), but a telefrag is not marked forced (`src/playsim/p_map.cpp:1782`, `:1867`), so it is judged like a claw | By reading |

`GetGuardPlate` reads a disc's shape from a model's `GuardPlate` line in MODELDEF
(`wadsrc/static/zscript/doombase.zs:1571`, `src/scripting/vmthunks.cpp:9425-9525`).

With no disc raised, every check leaves after one comparison, so ordinary mods are not changed.

**Who raises one:** nothing in the engine's scripts and nothing in RS_Avatar. DoomXR has no such function.

**Netplay:** SYNCED in play, because the script runs everywhere and the discs come from the same call on every machine.
The tables are deliberately not saved (`src/playsim/p_guard.cpp:61-64`), so someone who joins, or a machine that is
resynced, has no disc until the next call. If a shot lands in that gap, one machine blocks it and another does not.

---

## 9. The old claim flags

Before the holster core, a script told the engine "this hand is in a holster" through fields on the player:
`HolsterClaimMain/Off`, `HardpointClaimMain/Off`, `GrabClaimMain/Off` (`wadsrc/static/zscript/actors/actor.zs:1081-1104`).
The engine then turned a clean tap into a key press, F13 or F14 (`vk_openxrdevice.cpp:5760`, `vk_openxrdevice.cpp:5832`).

RS_Avatar's live scripts do not set any of them. They appear only in its `reference/retired_holsters/` folder. None of
them exist in DoomXR. `vr_holster_use_grip` only matters to them (`vk_openxrdevice.cpp:4958`), so that setting does nothing today.

`GripClaimMain/Off` is different: the support hold and the finger poses read it (see `03_HANDS.md`). Keep that one.

---

## 10. Haptics and climbing

| Buzz | Strength, time | Who feels it | Cite |
|---|---|---|---|
| Hand pickup | 0.4, 25 ms | You only | `src/playsim/p_vrtoolkit.cpp:546` |
| Hand use | 0.6, 30 ms | You only | `p_vrtoolkit.cpp:566` |
| Punch | 0.9, 60 ms | You only | `p_vrtoolkit.cpp:360` |
| Holster enter, store, draw, refuse | From the `VRGEAR` lump: 0.18 to 0.65 | You only; RS_Avatar plays it | `rs_avatar/VRGEAR.txt:64-67`, `rs_avatar/zscript/gear/look.zs:158` |
| Shot | 0.8, 150 ms | **You, for anybody's shot** | `src/playsim/p_map.cpp:6791-6803`; see `03_HANDS.md` §15 |

A script has five calls: `VRHaptic`, `VRHapticFreq`, `VRHapticEx`, `VRHapticHold` on the level
(`wadsrc/static/zscript/doombase.zs:1395-1425`), and `RSHaptics.Vibrate`. The last is a bridge onto the first four
(`src/playsim/rs_haptics.cpp:4-9`). RS_Avatar uses `VRHapticEx`.

`HandClimbStep` (`src/playsim/p_vrhand.cpp:255-323`) works out how far to move a player who holds on and pulls. The script
moves him. Its own comment says it was "Added for ZelDoom's cellar ladders" (`:271`). SYNCED.

---

## 11. What looks wrong

Most serious first. All from reading; none was reproduced.

**1. Moving your hand toward any wall grunts and buzzes.** A push looks for something to use up to 12 units past the hand
(`src/playsim/p_vrtoolkit.cpp:560-562`). When the trace meets a plain solid wall, the use code plays Doom's "can't use"
sound and answers *yes* (`src/playsim/p_map.cpp:8406-8410`). The caller asked for no fail sound (`failSound` is false),
but that switch only covers a second check further down (`p_map.cpp:8526`). The *yes* then buzzes the controller as if a switch
had been pressed and starts the pause (`p_vrtoolkit.cpp:563-567`).

| Question | Answer |
|---|---|
| Does it need a button? | No. A grip squeeze facing a wall within 12 units does it too (`p_vrtoolkit.cpp:561-562`) |
| How fast? | 1 unit a tic or more, about 1 m/s, against your own body. Walking into a wall does not count |
| Which way? | Toward the wall. A hand sliding along it, or held still beside it, does nothing |
| How often? | At most once in 20 tics for each hand (`p_vrtoolkit.cpp:69`), so under twice a second. It is rate-limited but not blocked |
| On a flat screen? | Never. It needs a tracked hand (`p_vrtoolkit.cpp:372`) |
| Who notices? | Everyone hears the grunt. Only you feel the buzz (`p_vrtoolkit.cpp:566`) |

*What you would see:* in a corridor, reach or gesture at a wall: "oof" and a buzz.
*A second effect:* with the hand paused by the wall, a real switch beside it is ignored for over half a second.
*A third:* a map that runs an action when you "use" a wall gets it from a hand too (`src/playsim/p_map.cpp:8400-8404`).
*To settle it:* one minute in a headset, stock Doom, hand pushed at a wall from a step away.

**2. Taking an item also switches your weapon.** A squeeze sends the grip's key unless it began in a holster
(`vk_openxrdevice.cpp:5872-5877`). With default bindings the off grip is previous weapon and the main grip, on release,
next weapon (`wadsrc/static/engine/vr/commonbinds.txt:24-25`). The main grip does it after any length of squeeze, not only a
quick tap. Both grips together open the automap. Same cause as the two-handed one in `03_HANDS.md` §15.
Rebinding those buttons hides it.

**3. A decision, not a bug: berserk swings hit for twice Doom's maximum.** The speed bonus is applied before the ×10
(`src/playsim/p_vrtoolkit.cpp:345-349`), so 20 × 2 × 10 = 400. `docs/FEATURES.md:150` describes exactly this, so it was meant.
What is missing is a menu row. The console command is `vr_melee 0`, and only the host's counts.

**4. The distance grab runs with no RS_Avatar and does nothing useful.** Small: the player sees nothing. It blocks the near
grab (`src/playsim/p_vrtoolkit.cpp:523`) and the holsters (`src/playsim/p_vrgear.cpp:545-546`) for that hand, but without
RS_Avatar there are no holsters and nothing is marked for the near grab. What is left is a wasted search each tic.

**5. Pickup and hand use ignore the holsters.** §1.2. A draw from the chest can also open a door or take a pack.

**6. Lump tables outlive an in-process restart.** `VRGEAR`, `VRGRAB` and `MASSDEF` are read once and guarded by a flag
nothing clears (`src/playsim/p_vrgear.cpp:271-272`, `src/playsim/p_vrgrab.cpp:276-277`). Switching launcher profile
restarts inside the same process (`src/menu/profiledef.cpp:28-42`). The next mod set keeps the old holsters and weights,
and these are game rules. Two class pointers in the toolkit have the same problem and would point at freed classes
(`src/playsim/p_vrtoolkit.cpp:131`, `p_vrtoolkit.cpp:348`). A netgame relaunch is a new process, so it is safe. If one player switched
profile and then joined by another route, he could have different holsters from everyone else.

**7. A late joiner misses a raised shield.** §8. Small: the next tic fixes it, if the script raises the disc every tic as
the engine asks.

**8. Comments and docs that are out of date.**
- `docs/FEATURES.md:148` promises a tap on the controller when a switch or door is used. A plain wall gives the same tap.
- The shield's note about telefrags and crushers (`src/playsim/p_guard.cpp:477-480`) is wrong about both. See §8.
- The comment on the shield's debug print says debug 1 "is the default" (`src/playsim/p_guard.cpp:370`); the default is 0 (`p_guard.cpp:37`).
- The arbiter's comment says "Holster > Stabilize > Modifier > Plain" (`vk_openxrdevice.cpp:4861`); the code is the order
  in §1.3.

**Passed to report 06:** items 6 and 7.

---

## 12. Doubles and leftovers

### Three grabs, one answer

| | Near grab (toolkit) | Distance grab core | RS_Avatar `zscript/grab` |
|---|---|---|---|
| Where | Engine | Engine | RS_Avatar |
| Moves the thing | Yes, itself | Never | Yes, for the core |
| Runs without RS_Avatar | Yes | Yes, half | No |
| Runs with RS_Avatar | Yes | Switched off by its lump | Not registered |
| Has anything to grab | Only `+VRGRABBABLE`; none exists | Nothing, with RS_Avatar | Nothing |

So with RS_Avatar loaded, **no grab in the engine can pick anything up**. The only thing that works is the hand pickup of
§7. A clean engine keeps one. The near grab is the better one to keep: it is much smaller, moves things itself, and
needs no partner script.

### CUT? candidates

| What | Lines | Evidence | Note |
|---|---|---|---|
| Distance grab core, `src/playsim/p_vrgrab.cpp`, `.h` | 1,501 | (a) RS_Avatar's lump disables it and its handlers are not registered (`rs_avatar/VRGRAB.txt:79-80`, `rs_avatar/MAPINFO.txt`); (b) nothing else calls `PopAction`, and DoomXR never had it | **Cannot be cut on its own.** RS_Avatar and the fitting room both stop loading without it. See "What each cut drags with it" |
| Guard volumes: `src/playsim/p_guard.cpp`, `.h`, the hooks in `p_map.cpp`, `p_interaction.cpp`, `vmthunks.cpp:9425-9525` | ~1,300 | (a) nothing in the engine's scripts or RS_Avatar raises one; (b) not in DoomXR | Good code with a real use for shields, written for RS_ShieldSaw (`src/playsim/p_guard.h:9`). A note in it refers to a ruling by the owner on how it should work (`src/playsim/p_guard.cpp:41`), so it was asked for. Cutting it is a choice about features, not about mess |
| Holster desk tests, `src/playsim/p_vrgear.cpp:1028-2371` | 1,344 | (a) only run from two console commands (`p_vrgear.cpp:1043`, `p_vrgear.cpp:1837`); (b) their hooks in the tick do nothing otherwise (`src/playsim/p_user.cpp:2061`, `p_user.cpp:2180`) | They are the only proof the holsters work. Move them to a test build rather than delete |
| Grab self-test, `src/playsim/p_vrgrab.cpp:1155-1399` | 245 | One console command (`p_vrgrab.cpp:1163`) | Goes with the core |
| Old claim flags, F13/F14, `vr_holster_use_grip`, the hardpoint half of the arbiter | ~150 | (a) not set by the engine's scripts or RS_Avatar's live files; (b) not in DoomXR | Leaves the arbiter with four meanings instead of six |

### MOVE OUT

Both work. Both were made for one game, by their own comments. Neither has a caller in the engine's scripts or RS_Avatar.

| What | Lines | Why | Note |
|---|---|---|---|
| `RSHaptics`, `RSHapticsService` | 213 | "[SELACO] RSHaptics: RemaSelaco's controller pulses from ZScript, on REMA" (`src/playsim/rs_haptics.cpp:2`) | It also holds the switch that turns shot haptics off for a mod (`src/playsim/p_map.cpp:6733-6738`, cleared at `src/p_setup.cpp:405-407`). Other lines: `src/CMakeLists.txt:989`, `wadsrc/static/zscript.txt:361` |
| `HandClimbStep`, `src/playsim/p_vrhand.cpp:255-323` | ~70 | "Added for ZelDoom's cellar ladders" (`:271`) | Not quite self-contained: it keeps values on the player and in savegames (`src/playsim/d_player.h:563-570`, `src/playsim/p_user.cpp:892-894`, `:2701-2705`), and is declared at `wadsrc/static/zscript/actors/player/player.zs:3887` |

### What each cut drags with it

**Distance grab.** All of this goes in one change:

| Where | What |
|---|---|
| Keep | `VRGrab_Mass` and `MASSDEF` (about 80 lines). Punching reads a gun's weight through them (`src/playsim/p_vrtoolkit.cpp:353`). Move them next to the punch code |
| RS_Avatar | The three `zscript/grab/*.zs` files and their lines `rs_avatar/zscript.txt:22-24`. **And `rs_avatar/MODELDEF.grab`:** it names `RAB_Mark` (`:5`), a class from those files, and an unknown class in MODELDEF stops the game at start (`src/r_data/models.cpp:5169-5171`) |
| The fitting room | `tools/fittingroom` calls `VRGrab.Palm` twice (`tools/fittingroom/pk3/zscript/rsfit/room.zs:677`, `:803`). `03` keeps the fitting room, so it needs that one answer from somewhere |
| Engine | `src/playsim/p_vrgear.cpp:451`, `:544`; `src/playsim/p_vrtoolkit.cpp:523`; `src/playsim/p_user.cpp:920`, `:2184`, `:2331`, `:2375`, `:2392`, `:2713` (savegames and the late-join copy); `src/g_game.cpp:2683`; `src/g_level.cpp:509`; `src/scripting/vmthunks.cpp:10727-10798`; `wadsrc/static/zscript/doombase.zs:3517` on; `src/CMakeLists.txt:995` |

**Shield.** Also `src/p_setup.cpp:683-686`, `src/CMakeLists.txt:999`, the three functions at
`wadsrc/static/zscript/actors/player/player.zs:3912`, and the `GuardPlate` word in MODELDEF (`src/r_data/models.cpp:5354`).
Without the word, a model file that uses it prints a warning and still loads (`src/r_data/models.cpp:5706`).

**One gap in this evidence.** Your VR gun packs (RSQ, the BD22 VR pack) are not among the repos on this machine. They ask
RS_Avatar about the pouch through its service, which stays. If they also buzz through `RSHaptics`, that row changes.

---

## 13. Settings

"Shared" means what a netgame does with it. Only the last two are in a menu.

| Setting | Default | Saved | Shared | Read at |
|---|---|---|---|---|
| `vr_toolkit` | on | yes | **host decides** | `src/playsim/p_vrtoolkit.cpp:40`. Off stops touch, grab, use, pickup and punch |
| `vr_toolkit_swing_min` | 3.0 units a tic | yes | host decides | `p_vrtoolkit.cpp:41` |
| `vr_hand_use` | on | yes | host decides | `p_vrtoolkit.cpp:43` |
| `vr_hand_pickup` | on | yes | host decides | `p_vrtoolkit.cpp:44` |
| `vr_hand_use_reach` | 12 units (2 to 64) | yes | host decides | `p_vrtoolkit.cpp:45`, `p_vrtoolkit.cpp:554` |
| `vr_melee` | on | yes | host decides | `p_vrtoolkit.cpp:48` |
| `vr_melee_speed_min` | 3.5 units a tic | yes | host decides | `p_vrtoolkit.cpp:49` |
| `vr_melee_damage_scale` | 1.0 | yes | host decides | `p_vrtoolkit.cpp:50` |
| `vr_guard_deflect` | off | yes | host decides | `src/playsim/p_guard.cpp:47` |
| `vr_holster_reach` | 1.0 (0.5 to 2) | yes | each player sends his own | `src/d_netinfo.cpp:91`, `src/playsim/p_vrtorso.cpp:188` |
| `vr_holster_grip_owns` | on | yes | no | `src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:227` |
| `vr_holster_use_grip` | on | yes | no | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1053`. **Does nothing** (§9) |
| `vr_secondary_button_mappings` | on | yes | no | `hw_vrmodes.cpp:965`. In both menus |
| `vr_enable_haptics` | on | yes | no | `hw_vrmodes.cpp:1084`. In the REMA menu |

**Debug only, never saved:** `vr_gear_debug`, `vr_gear_diag`, `vr_grab_debug`, `vr_toolkit_log`, `vr_guard_debug`,
`vr_grip_debug`, `rs_haptics_log`. They print and change nothing.

**Commands:** `vr_gear_selftest`, `vr_gear_play`, `vr_grab_selftest`. The first two write into player 1's command, so use
them alone and offline.

---

## 14. Lumps and script functions

| Lump | One line | Shipped by |
|---|---|---|
| `VRGEAR` | `spot HipL { type gun at 0.00 0.18 -0.70 radius 0.14 hang 0 80 -10 }` | RS_Avatar |
| | `emptyhand Fist MyFist` and `feel draw { pulse 0.65 6 }` | |
| `VRGRAB` | `rule class Ammo allow weight 0.6`, `tune { reach 512 }`, `clearrules` | RS_Avatar, to switch it off |
| `MASSDEF` | `mass "Shotgun" 3.2` | RS_Avatar |
| `GuardPlate` in MODELDEF | A shield's disc, in the model's own units | Nobody protected |

All players must load the same ones. They are read once a run.

| Call | What it does | Netplay |
|---|---|---|
| `VRGear.PopAction(pnum)` | The next "this hand pressed this spot" | SYNCED, play code only |
| `VRGear.SetSpotBits / SetContent / SetAssigned / Post` | The rules tell the core what is where | SYNCED, play code only |
| `VRGear.HandAt / HandBusy / HandInSpot / SpotPose` | Ask about a hand or a spot | SYNCED |
| `VRGrab.*` | The distance grab's queue and state | SYNCED |
| `VRToolkit.Touched / Held / HeldBy / Drop` | What a hand touches or holds | SYNCED |
| `OnVRHandTouch`, `OnVRHandUntouch`, `OnVRGrab`, `OnVRRelease`, `OnVRSwingHit` | On the thing itself (`wadsrc/static/zscript/actors/actor.zs:1496-1500`) | SYNCED |
| `VRHand(VRHandEvent e)` | The same in an event handler (`wadsrc/static/zscript/events.zs:143-153`, `events.zs:261`) | SYNCED |
| `players[i].GetVRHandMotion(hand)` | How fast a hand moves | SYNCED |
| `players[i].SetGuardVolume / ClearGuardVolume / GetGuardBlock` | Raise a shield, lower it, ask what it stopped | SYNCED, play code only |

A rock you can pick up and throw, in any mod:

```
class ThrowRock : Actor
{
	Default { Radius 6; Height 12; +VRGRABBABLE; VRGrabPoint (0, 0, 6); }
	States { Spawn: BON1 A -1; Stop; }
	override void OnVRSwingHit(Actor who, int hand, double speed)
	{
		A_ChangeVelocity(speed, 0, 2, CVF_RELATIVE);
	}
}
```

---

## 15. Not settled

| Question | What would settle it |
|---|---|
| Does the wall grunt happen as often as the code says? | One minute in a headset with stock Doom |
| Do the holsters and the toolkit stay in step on two machines today? | `tools/vrtoolkit_test/run.sh`, and a two-machine holster run. Neither was run here |
| Does the hand-use trace catch switches it should not, such as one you can only just reach through a gap? | A test map with a low window. The trace is flat, so height never stops it |
| How often does an ordinary player trip the distance grab without RS_Avatar? | `vr_grab_debug 1` in a headset for five minutes |
| Does anything in the RSQ or BD22 packs call `RSHaptics` or a shield? | A search in those packs, which are not here |
