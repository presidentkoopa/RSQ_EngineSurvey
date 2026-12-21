# 07. The avatar contract: every place RS_Avatar stands on the engine

**Engine:** UZDXREMA, code commit `1f598f452a`. **Mod:** RS_Avatar as cloned 2026-12-21.
**Question answered:** the owner called avatar a critical system. So what, exactly, may nobody break or cut?

**Checked:** all of the mod's live script, lumps, settings, menus and keys were read, and the engine line behind each
hook was opened. The body-list generator was run once on a scratch copy (section 7.3). Five copied tools were compared
byte for byte. **Not checked:** nothing was compiled. No headset, no two-player run. Where a finding is "by reading",
a run could still prove it wrong.

**Engine only.** The games were not weighed. If a game also uses one of these hooks, that is not counted here.

How the rig, the arms, the fingers and the holsters work inside is in `02`, `03` and `04`. This report owns the border
between the mod and the engine. Paths that start with `src/`, `wadsrc/` or `docs/` are in the engine. Paths that start with
`rs_avatar/`, and short names such as `handler.zs`, `gear.zs`, `look.zs`, `fitmode.zs` and `CVARINFO.txt`, are in the mod.

---

## In plain words

1. RS_Avatar does very little by itself. It puts a body in the world for each player and says "this is a body". The
   engine does the rest: drawing it, bending the arms, closing the fingers, keeping it under your head.
2. The holsters are shared work. The engine decides where a holster is and when your hand is in it. The mod decides what
   happens when you squeeze.
3. **So the engine and the mod are tied together in about 120 places.** This report lists them. Nearly all of them exist
   only in your engine. If one is renamed or removed, the body or the holsters stop, often with no error message.
4. **The mod is safe for co-op.** Its holster rules work out the same answer on every player's machine.
5. **But by reading, a friend's body in co-op is drawn on top of you instead of where he stands.** That is the engine's
   fault, not the mod's. It happens while the place where he stands is in view. It needs two players and one look to confirm.
6. **The mirror may show you without a head and helmet.** Also by reading. One look settles it.
7. **Do not run `genbodies.py` today.** The mod's README tells you to. It stops half way and the mod no longer loads.
8. The menu offers a body, "Lillwasa Doomguy", that is no longer installed. Pick it and you have no body.
9. The README sells "Pull it to your hand". That is switched off, inside the mod, in two places.
10. Two switches do nothing: "Draw the avatar's joints" in the menu, and a hidden one for the mirror's height.
11. Four holster settings (left-handed, sitting, standing height, holster size) work but are in no menu.
12. A 34 MB folder is packed into the mod and the game never opens it. Take it out of the pack, but **do not delete it**: it
    holds the master hands that every finger pose is made from.

---

## The table

| Feature | What it does | Who uses it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1.1 Body role (`VRRigRole 1`) | Tells the engine an actor is a player's body | RS_Avatar | Yes, body `c_doom_marine` | LOCAL | One posed model per player | - | **CORE** |
| 1.2 Worn things (`WornOnBody`) | Draws the helmet on the head bone | RS_Avatar | Yes | LOCAL | One more model | - | **CORE** |
| 1.3 Body tint (`ModelTint`) | Red when hurt, green or blue by armour | RS_Avatar | Yes | LOCAL to draw, set from SYNCED values | Nothing measurable by reading | - | **CORE** |
| 1.4 Fades and hiding (`PlacementPrefix`, `VisibleCVar`) | Thins the torso when you look down, hides the pawn sprite | RS_Avatar | Yes | LOCAL | A discard test per body pixel | 1.1's own head hide | **CORE** |
| 1.5 Body list (`VRAVATAR`, `.avatar` files) | Which bodies exist and how each is built | RS_Avatar | Yes | Class name reaches the sim, same file on all machines | Read once | - | **CORE** |
| 1.6 Hand lumps | How hands sit on guns | RS_Avatar | Yes | `VRGUNFIT` is SYNCED data, the rest LOCAL | Read once | - | **CORE** |
| 1.7 Holster core (`VRGear`, `VRGEAR`) | Where holsters are and when a press counts | RS_Avatar, the engine's VR toolkit | Yes | SYNCED, fed by COMMAND | Per player per tic | - | **CORE** |
| 1.8 Game torso (`VRTorso`) | The body the holsters hang on | RS_Avatar | Yes | SYNCED, fed by COMMAND | Per player per tic | The drawn body (`02`) | **CORE** |
| 1.9 Synced hands (`GetVRHand`, `GetVRHead`) | Where a player's hands and head are | RS_Avatar, any VR mod | Yes | COMMAND | - | `HmdPos`, `RigHandPos` (local only) | **CORE** |
| 1.10 Fit mode hooks | Lets the sticks move the hand model | RS_Avatar | No, on request | LOCAL plus one net event | - | Fit bench (`03`) | **CORE** for the mod's fit menu |
| 1.11 Mirror | A panel that shows you yourself | RS_Avatar | No | Single player only | A whole second view | - | **KEEP** |
| 1.12 Hand buzz (`VRHapticEx`) | Buzzes one hand | RS_Avatar | Yes | LOCAL | - | `03` | **CORE** |
| 1.13 Distance grab (`VRGrab`, `VRGRAB`, `MASSDEF`) | Pull a thing to your hand | The pull: nobody. RS_Avatar ships it off. The weights: the engine's VR toolkit | Core always runs. With RS_Avatar no rule matches. **Without it the engine's own rule table is on** (8.3) | SYNCED | A search per hand per tic | VR toolkit grab (`04`) | The pull **CUT?**, the weights **KEEP** (8.3) |
| 1.14 Body recorder and own height commands | Menu commands | RS_Avatar's menu | On request | LOCAL | - | - | **KEEP** |
| 2.2 Script calls nobody makes | 12 `VRAvatarTable` calls, `VRTorso.Freeze` and four more | No live caller in these repos | - | mixed | None | - | **UNKNOWN**, see 2.2 |

---

## 1. The contract

Each row below is a thing the engine must keep doing.

### 1.1 The body actor

The mod's handler runs once a tic on every machine, for every player (`rs_avatar/zscript/avatar/handler.zs:49`). For each
one it reads that player's own `vr_avatar` (`handler.zs:58`), asks the engine which class that is (`handler.zs:91`),
spawns it with the ordinary networked spawn (`handler.zs:109`), and keeps it at the pawn's feet (`handler.zs:125`).

| Hook | Mod uses it at | Engine does it at | What breaks without it |
|---|---|---|---|
| `VRAvatarTable.ActorName(name)` | `handler.zs:91` | `src/scripting/vmthunks.cpp:10328` | No body for anyone |
| Field `VRRigRole` | `handler.zs:127`, again every tic at `actor.zs:67` | Declared `wadsrc/static/zscript/actors/actor.zs:790`; read `src/r_data/models.cpp:1865`, `:4565`, `:4618`, `src/r_data/vr_rig.cpp:2237` | The body draws as a stiff model lying on its side |
| Field `VRRigHand` | `handler.zs:128`, read at `fitmode.zs:216` | `src/r_data/vr_rig.cpp:2621` | Fit mode cannot tell the hands apart |
| Field `target` = the owning pawn | `handler.zs:164` | `src/r_data/vr_avatar_pose.cpp:2011-2017`, `:3221` | Every body takes your own hands; your own head is not hidden |
| `A_ChangeModel(own class)` once | `actor.zs:86` | stock | Parts of the model cannot be hidden later |
| Class name match | `VRAVATAR.txt` | `src/r_data/vr_avatar_pose.cpp:1570-1606` | Wrong body data on the actor |

`target` is worth a warning. It is a normal Doom field with a new meaning here. The engine decides "is this my body or
someone else's?" only from it.

The mod is careful in two places that the engine must not undo. The body is spawned with the normal `Spawn`, not the
client-side one, so it exists on every machine and is part of the consistency hash. And it takes no dice: the class is
marked `+SYNCHRONIZED` with the note "no playsim randomness of its own" (`rs_avatar/zscript/avatar/actor.zs:33`).

### 1.2 The helmet

| Hook | Mod | Engine | Without it |
|---|---|---|---|
| `WornOnBody`, `WornOnBone` | `handler.zs:249-250` | Declared `wadsrc/static/zscript/actors/actor.zs:744-745`; used `src/r_data/models.cpp:1775-1777` | The helmet stands at your feet |
| `A_ChangeModel` with a surface skin | `helmet.zs:193`, `:196` | stock model code | A body with its own helmet wears two |

`WornOfs` and its angle partners exist (`wadsrc/static/zscript/actors/actor.zs:746`) and this mod does not use them.

### 1.3 Body colour

`colour.zs:98-114` writes `ModelTint` and `ModelTintAmount`. The engine reads them at
`src/rendering/hwrenderer/scene/hw_sprites.cpp:575-588`. Both are drawing only. Every value they come from (health,
armour, the owner's settings) is the same on all machines.

### 1.4 Fading and hiding

| Hook | Mod | Engine | Without it |
|---|---|---|---|
| `PlacementPrefix = 'rsa_body'` | `handler.zs:152` | `src/r_data/models.cpp:760-781`, `:794-820` | Looking down, your chest fills the view |
| `VisibleCVar = 'rsa_pawn_sprite'` on the player's pawn | `handler.zs:182`, undone `:178-179`, `:299-300` | `src/rendering/hwrenderer/scene/hw_sprites.cpp:1165-1169` | The Doom marine sprite stands inside your body |
| Shader fade | - | `wadsrc/static/shaders/glsl/main.fp:5062-5092` | Same as the first row |

The engine builds the setting names itself: the prefix plus `_eyefade_far`, `_eyefade_near`, `_lookdown_fade`,
`_lookdown_start`, `_lookdown_end`, `_lookdown_keep`, `_lookdown_far` (`src/r_data/models.cpp:768-811`). A search for
the full name finds nothing in the engine. **They are used. Do not cut them on a name search.**

### 1.5 Lumps and files

| Lump | Mod's file | Engine reads it at | What it holds | Must match in a netgame? |
|---|---|---|---|---|
| `VRAVATAR` | `VRAVATAR.txt`, 5 bodies | `src/r_data/vr_avatar.cpp:518` | Name, class, data file | Yes. The class is spawned in game code |
| `.avatar` data files | one per body, under `models/avatars/` | `src/r_data/vr_avatar.cpp:567` | Bones, eye height, hand rests, scale | Drawing only |
| `VRHANDPOSE` | `VRHANDPOSE.rsq`, 1,699 lines | `src/r_data/vr_avatar.cpp:136` | Finger angles on named guns | Drawing only |
| `VRHANDFIT` | `VRHANDFIT.txt`, 1 line of data | `src/r_data/vr_avatar.cpp:376` | Longer fingers for one body | Drawing only |
| `VRWEARFIT` | `VRWEARFIT.rsq` | `src/r_data/vr_avatar.cpp:411` | How gun-pack fingers map to a body | Drawing only |
| `VRHANDS` | `VRHANDS.rsq` | `src/r_data/models.cpp:3004` | Which model parts are hands | Drawing only |
| `VRWEAR` | `VRWEAR.rsq` | `src/r_data/models.cpp:3023` | Which hand wears which pose | Drawing only |
| `VRGEAR` | `VRGEAR.txt`, 8 spots | `src/playsim/p_vrgear.cpp:274` | Holsters, sounds, buzzes, aliases | **Yes** |
| `VRGRAB` | `VRGRAB.txt` | `src/playsim/p_vrgrab.cpp:282` | Distance grab, here switched off | **Yes** |
| `MASSDEF` | `MASSDEF.txt`, 39 lines of data | `src/playsim/p_vrgrab.cpp:290` | Weights in kilograms | **Yes** |
| `VRGUNFIT` | `VRGUNFIT.rsq`, 28 guns | `src/playsim/p_vrgunfit.cpp:33` | Gun size and grip point | **Yes** |

The "must match" rows are safe today. When players connect, the engine compares a checksum of every loaded file
(`src/d_net.cpp:2718-2728`).

Two details that catch people out:

- `.avatar` files are read strictly. An unknown word refuses the whole body, and `handrest` is required
  (`src/r_data/vr_avatar.cpp:703`, `:777`).
- `VRHANDPOSE.rsq`, `VRHANDS.rsq` and `VRWEAR.rsq` were generated from one gun pack, `03_BD22_VR-Reloaded_2.0.4e.pk3`
  (first line of `VRHANDPOSE.rsq`). They do nothing with any other weapons.

`RAGFIT.txt` looks like one of these and is not. The mod reads it (`rs_avatar/zscript/gear/look.zs:604-634`). The engine
never does.

### 1.6 Lumps the engine has that this mod does not ship

| Lump | Engine reads it at | Who ships one |
|---|---|---|
| `VRBODYSOCKET` | `src/r_data/vr_avatar.cpp:1083` | Nobody in these repos. Saved body-socket seats |
| `VRGUNSEAT` | `src/playsim/p_vrgunseat.cpp:289`, `src/r_data/vr_posebench.cpp:149` | See `03` |
| `VRWEIGHT` | `src/r_data/vr_weight.cpp:416` | The engine itself, `wadsrc/static/vrweight.txt` |
| `vrhandcurl.txt` | `src/r_data/vr_avatar.cpp:192` | The engine itself. Required: with no curl data the fingers are not posed (`src/r_data/vr_avatar_pose.cpp:2022`) |

### 1.7 The holsters

Order matters, and it is the engine that sets it. Each player tic runs: latch the hands, update the torso, update the
gear (`src/playsim/p_user.cpp:2170-2180`). After that the mod's handlers run. `RAG_Rules` takes the presses the engine
queued. `RAG_Look` then draws what the rules did. The mod's `MAPINFO.txt` says the look must stay after the rules.

**What the rules use** (`rs_avatar/zscript/gear/gear.zs`, runs on every machine):

| Hook | Mod | Engine | Without it |
|---|---|---|---|
| `VRGear.PopAction` | `gear.zs:848` | `src/scripting/vmthunks.cpp:10671` | Holsters light up and nothing happens |
| `VRGear.SetSpotBits` | `gear.zs:870` | `:10624` | No spot is ever live |
| `Content`, `SetContent`, `Assigned`, `SetAssigned` | `gear.zs:53`, `:263`, `:285`, `:306` | `:10627-10630` | Guns are forgotten |
| `PrevWeapon`, `SetPrevWeapon`, `SetDraw`, `DrawTic`, `DrawClass` | `gear.zs:725`, `:739`, `:572`, `:894`, `:904` | `:10631-10635` | Grenades do not give your gun back |
| `Post` | `gear.zs:518`, `:575`, and 14 more | `:10683` | No sound, light or buzz |
| `SpotCount`, `SpotType`, `SpotRule`, `SpotLive`, `SpotHoldCount/Weapon/Ammo` | `gear.zs:35`, `:253`, `:383-401`, `:484` | `:10597-10608`, `:10625` | Rules cannot tell a holster from a pouch |
| `EmptyHandCount`, `EmptyHandAt`, `IsEmptyHand`, `FiledAs`, `OwnHome` | `gear.zs:140-204`, `:560` | `:10609-10613` | The off-hand copies of guns never fit a holster |
| `HandInSpot`, `HandBusy` | `gear.zs:892-893` | `:10621`, `:10623` | The gun pack's ammo pouch stops working |
| `OffhandWeapon`, `bOffhandWeapon`, `PSP_OFFHANDWEAPON`, `WF_TWOHANDSTABILIZED` | `gear.zs:65`, `:318`, `:343`, `:359` | From DoomXR | Left-hand guns |

`gear.zs:883` also answers a service called `RAG_RSQTR_RigService`. Its caller is the BD22 VR gun pack, which is not in
these repos.

**What the look uses** (`rs_avatar/zscript/gear/look.zs`, this machine only):

| Hook | Mod | Engine |
|---|---|---|
| `VRGear.EventSeq`, `Event` | `look.zs:186`, `:193` | `src/scripting/vmthunks.cpp:10636`, `:10690` |
| `VRGear.SpotPose`, `SpotLength`, `SpotHang`, `SpotShow`, `HandAt`, `MainLeft`, `RoomMetres` | `look.zs:281-284`, `:407`, `:446`, `:576-583` | `:10603-10605`, `:10618-10619`, `:10638`, `:10660` |
| `VRGear.FeelLength`, `FeelPulse`, `SoundOf` | `look.zs:136-141`, `:170` | `:10614-10615`, `:10648` |
| `VRTorso.Valid`, `Yaw`, `RecenterCount`, `ViewLean` | `look.zs:393`, `:397`, `:406`, `:434` | `:10706-10719` |
| `VRTurnYaw`, `GetVRHand`, `GetVRHead` | `look.zs:418`, `:443-444`, `:333` | `wadsrc/static/zscript/actors/actor.zs:1205`, `src/playsim/p_vrhand.cpp:209`, `:226` |
| `Actor.SpawnClientSide` | `look.zs:328` and 6 more | stock UZDoom 5 |
| `level.VRHapticEx` | `look.zs:158`, `:401-402` | `src/scripting/vmthunks.cpp:8658-8664` |

**One number is written in both halves.** The game torso uses 34 map units to a metre, fixed
(`src/playsim/p_vrtorso.cpp:35`). So does the look (`rs_avatar/zscript/gear/look.zs:32`). The drawn hands use the setting
`vr_vunits_per_meter`, which starts at 34 (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:667`). Change that
setting and the rings no longer sit where the hands reach. The holsters stay the same on all machines, which is right.

### 1.8 Fit mode

| Hook | Mod | Engine |
|---|---|---|
| `SuppressVRInput` | `fitmode.zs:472`, `:481`, off `:169` | `src/scripting/vmthunks.cpp:8470-8475` |
| `GetRawStickMove`, `GetRawStickTurn` | `fitmode.zs:485-486` | `:8498-8503`, `:8521-8526` |
| `VRAvatarTable.RigHandValid`, `RigHandPos`, `EyeAboveFloor` | `fitmode.zs:354-372` | `:10856`, `:10863`, `:10889` |
| `GetWeaponFit`, `SetWeaponFit` | `fitmode.zs:242`, `:297` | `:10360`, `:10368` |

These calls are local and the mod treats them so: it uses them only for the player on this machine
(`fitmode.zs:463`, `:553`).

### 1.9 The mirror

The mirror is a camera actor and a panel. It uses the stock `TexMan.SetCameraToTexture` (`mirror.zs:161`) and the
DoomXR field `HmdPos` (`mirror.zs:180`). It turns itself off in any netgame, because it is spawned from one machine's
own setting (`mirror.zs:79-88`). That is the right choice.

---

## 2. The other direction

### 2.1 What the engine assumes about the mod

The engine has no RS_Avatar class name in it. The class comes from `VRAVATAR`. What it does have is setting names. All of
these are created by the mod and looked up by text in the engine:

| Setting | Looked up at | If the name is missing |
|---|---|---|
| `vr_avatar` | `src/r_data/vr_rig.cpp:673`, `:2244`, `:2634`; `src/r_data/vr_avatar_pose.cpp:1399`, `:1580`; `src/r_data/vr_avatar.cpp:1298` | Red line "is RS_Avatar loaded?", no body (`vr_rig.cpp:2245`) |
| `vr_avatar_fullbody` | `src/r_data/vr_avatar_pose.cpp:247` | Treated as off |
| `vr_avatar_headless` | `src/r_data/vr_avatar_pose.cpp:269` | Bodies keep their own heads |
| `vr_fit_height` | `src/r_data/vr_rig.cpp:375`, `:2326`; `src/r_data/vr_bodyinfer_input.cpp:169` | Red line from "Set my height"; body sized by itself |
| `vr_fit_armspan` | `src/r_data/vr_avatar_pose.cpp:1851` | Arms keep the model's length |
| `vr_fit_aimray` | `src/r_data/vr_rig.cpp:1247` | No line |
| `vr_fit_hand_<body>_<R or L>` | `src/r_data/vr_rig.cpp:679` | Hand model not shifted |
| `rsa_body_*`, `rsa_helmet_*` | `src/r_data/models.cpp:768-811` | No fading |

Another mod that wants its own bodies must create the same names.

These live in the mod on purpose. A setting cannot be declared by both: a mod that names an engine setting in `CVARINFO`
stops the game at start.

### 2.2 What the engine offers that nothing calls

The search covered every live script in RS_Avatar, RS_Radiance, RS_Ballistics and the engine itself, and the engine repo's `tools/`.

| Call | Evidence that nobody calls it | Note |
|---|---|---|
| `VRAvatarTable.Count`, `NameAt`, `Measured` | No call found. The mod's menu list is a fixed list written by `genbodies.py` (`MENUDEF.txt:1-12`) | `NameAt` is what the menu should be built from |
| `GetGunData`, `SetGunData`, `GunMeshKey`, `GetBodyData`, `SetBodyData`, `BodySocketKey`, `SocketInForce`, `SocketWorld`, `BodyYaw` | No call found, not even in the Fitting Room | |
| `VRTorso.Freeze` | Only old scripts in RS_Avatar's `reference/`, which are not packed. Its own comment says it does nothing | `src/scripting/vmthunks.cpp:10847` |
| `VRTorso.Get`, `Anchor`, `StandEye`, `SeatedEye` | No call found | |

This is one kind of evidence, not two. The BD22 VR gun pack was not available. So these are **UNKNOWN**, not CUT?. Opening that pack
would settle most of them.

**Two groups look uncalled and are not:**
- The ten `VRAvatarTable.Bench...` calls. The Fitting Room calls nine of them. It lives in the engine repo, `tools/fittingroom/pk3/zscript/rsfit/engine.zs:4-12`.
- `VRGunFit.Size`, `Socket`, `Sized`. A tool in the engine repo writes them into its copy of the gun pack
  (`tools/claude_bridge/scripts/rsq_rema_tables.py:27-37`). A pack made with it stops loading if they go.

### 2.3 Signatures

Every native call the mod makes was held against its declaration in `wadsrc/static/zscript/doombase.zs` (`:1322`,
`:1349`, `:1356`, `:1416`, `:3277-3420`, `:3426-3515`, `:3517-3548`, `:3564-`), `actor.zs` and `player.zs`. The
argument order, types and return lists all fit. No mismatch was found.

---

## 3. What else in the engine leans on these hooks

The engine's own VR toolkit (punching, grabbing, shoving, see `04`) borrows two things from the holster and grab code. So
neither can be cut cleanly without touching it:

| Borrowed | Where |
|---|---|
| "Is this hand empty?" from the gear list | `src/playsim/p_vrtoolkit.cpp:343`, `:523` |
| "How heavy is this?" from the grab core | `src/playsim/p_vrtoolkit.cpp:353` |

With no `VRGEAR` lump loaded the engine treats Doom's own `Fist` as the empty hand (`src/playsim/p_vrgear.cpp:275`). With
no `MASSDEF` lump it works a weight out from the thing's size (`src/playsim/p_vrgrab.cpp:379-397`). So the toolkit still
works without RS_Avatar.

---

## 4. Netplay

| Part | Where it runs | What it reads | Verdict |
|---|---|---|---|
| `RSAV_Handler` bodies and helmets | Every machine, every player | Each player's own settings, which the engine sends round | SYNCED. Clean |
| `RSA_BodyColour` | Every machine | Health, armour, owner's settings | Clean |
| `RAG_Rules` holster rules | Every machine | Only the engine's queue and the player's weapons | SYNCED. Clean. No local setting, no local player, no dice |
| `RAG_Look` | This machine only | The engine's event ring | LOCAL. It spawns only client-side actors |
| `RSA_MirrorHandler` | Single player only | One machine's setting | Safe because it is off in netgames |
| `RSA_FitMode` | A net event starts it everywhere, one machine steers | See 7.7 and 7.8 | Clean for the hand and body fits. Weapon fit is a sleeping RISK |
| `RAB_*` grab scripts | Not registered | - | Not running |

Sounds in the look are played by the local machine. They do not touch the game's dice: the sound code uses its own
(`src/sound/s_doomsound.cpp:1470`).

---

## 5. Settings

### 5.1 The mod's settings

All are `user` settings. The engine saves them and sends each player's copy to the others.

| Setting (line in `CVARINFO.txt`) | Default | Read by | In a menu? |
|---|---|---|---|
| `vr_avatar` (7) | `c_doom_marine` | Mod `handler.zs:58`, engine (2.1) | Yes |
| `vr_avatar_fullbody` (17) | off | Engine only | Yes |
| **`vr_avatar_debug` (20)** | off | **Nobody** | Yes, does nothing |
| `vr_mirror` (30) | off | Mod | Yes and a key |
| `vr_mirror_dist`, `_fov`, `_standoff` (31, 33, 34) | 96, 70, 8 | Mod | No |
| **`vr_mirror_up` (32)** | 34 | **Nobody** | No |
| `vr_mirror_width`, `_height`, `_flip` (208-210) | 3, 2, on | Mod | Yes |
| `vr_fit_height`, `vr_fit_armspan` (45, 46) | 0 = not measured | Engine, mod | By command |
| `vr_fit_hand_<body>_<R or L>` (59-75) | empty | Engine by built name, mod | By command |
| `vr_fit_aimray` (89) | off | Engine | Set by fit mode |
| `vr_avatar_colour` (108), `vr_avatar_armour_colour` (101), `vr_avatar_breathe` (102), `vr_avatar_breathe_below` (103) | on, on, on, 33 | Mod `colour.zs` | Yes |
| `vr_avatar_helmet` (114) | on | Mod `handler.zs:201` | Yes |
| `vr_avatar_headless` (121) | on | Mod per player, engine local (7.9) | Yes |
| `rsa_helmet_eyefade_near`, `_far` (122-123) | 4, 14 | Engine by built name | Yes |
| `rsa_body_eyefade_near`, `_far` (164-165) | 0, 0 = off | Engine by built name | Yes |
| `rsa_body_lookdown_*` (175-179) | on, 12, 32, 0.53, 30 | Engine by built name | Yes |
| `rsa_pawn_sprite` (216) | 0 | Engine through `VisibleCVar` | No |

`vr_avatar_fullbody` and the engine's `vr_avatar_ownbody` answer nearly the same question. `fullbody` wins: it skips both
hiding branches (`src/r_data/vr_avatar_pose.cpp:3445`, `:3505`). Two menu rows for one idea.

### 5.2 Engine settings and commands the mod's menu and keys name

All of them exist.

| Name | Engine line | Default | Note |
|---|---|---|---|
| `vr_avatar_ownbody` | `src/r_data/vr_avatar_pose.cpp:157` | 1 | Saved |
| `vr_height_adjust` | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:668` | 0 | Saved |
| `vr_rig_debug` | `src/r_data/vr_rig.cpp:547` | 0 | **Debug.** Not saved. A number, but the menu treats it as on/off, so level 2 (`:1362`) cannot be reached |
| `vr_rig_fake` | `src/r_data/vr_rig.cpp:559` | off | **Debug.** Not saved |
| `vr_avatar_setheight` (command) | `src/r_data/vr_rig.cpp:350` | - | |
| `vr_bodyinfer_record` (command) | `src/r_data/vr_bodyinfer_record.cpp:546` | - | |
| `vr_control_scheme`, `vr_vunits_per_meter` | `hw_vrmodes.cpp:689`, `:667` | 0, 34 | Read by the mod, not in its menu |

### 5.3 Holster settings with no menu anywhere

These four are the holster core's own player settings. They are sent to other players, which is correct. No menu in the
engine or the mod shows them.

| Setting | Engine line | Default | What it does |
|---|---|---|---|
| `vr_stand_eye` | `src/d_netinfo.cpp:88` | 0 | Your standing eye height in metres. 0 uses 1.62 |
| `vr_seated` | `:89` | -1 | -1 works it out, 0 always standing, 1 always sitting |
| `vr_main_left` | `:90` | off | Your main hand is the left |
| `vr_holster_reach` | `:91` | 1 | Bigger or smaller holsters, 0.5 to 2 |

A left-handed player, a wheelchair player and a player who misses his holsters each need one of these. They are in the
console only. See `04`.

---

## 6. How another mod uses this

**Add a body.** Ship a class, a `MODELDEF` block, a data file and a `VRAVATAR` lump. No engine change is needed.

```
// VRAVATAR
avatar my_marine
{
    actor "MyMarineBody"
    data  "models/avatars/my_marine/my_marine.avatar"
}
```
```
// ZScript. MODELDEF binds to the class name, so each body needs its own class.
class MyMarineBody : RSA_AvatarBase {}
// CVARINFO: the hand fit is looked up by the body's name.
user string vr_fit_hand_my_marine_R = "";
user string vr_fit_hand_my_marine_L = "";
```

**Read a player's hand in game code.** This is the synced one. Always test the first value.

```
int ok; Vector3 at; double yaw, pitch, roll;
[ok, at, yaw, pitch, roll] = players[i].GetVRHand(0);   // 0 main, 1 off
if (ok) { /* safe to use in play code */ }
```

**Hang something on the body.**

```
helmet.WornOnBody = body;      // the posed body actor
helmet.WornOnBone = 'head';    // a role named in the .avatar file
helmet.target = body.target;   // so it hides and shows with the head
```

**Add a holster.** One line in a `VRGEAR` lump. Rules stay with RS_Avatar.

```
spot HipL { type gun at 0.00 0.18 -0.70 seated 0.27 0.12 -0.67 radius 0.14 hang 0 80 -10 }
```

Do not use `HmdPos` or `VRAvatarTable.RigHandPos` in game code. They are this machine's headset only
(`wadsrc/static/zscript/doombase.zs:3416`).

---

## 7. What looks wrong

### 7.1 In co-op, another player's body is drawn at your own head

By reading. Not run.

- The mod spawns a body for every player and keeps it at his feet (`rs_avatar/zscript/avatar/handler.zs:109`, `:125`).
- The engine then ignores that position. Any body with role 1 is placed under **this machine's** eye, on its owner's floor height
  (`src/r_data/vr_rig.cpp:2483-2485`, `:2265`), facing **this machine's** heading (`:2478`), sized by this machine's
  `vr_fit_height` (`:2326`). There is no branch for whose body it is (`:2234-2237`).
- Every way to that code was followed: the draw (`src/r_data/models.cpp:1756`), the helmet (`:1782`) and the arms
  (`src/r_data/vr_avatar_pose.cpp:2105`). None asks whose body it is before or after.
- If his floor is above your eye the engine refuses and draws no body at all (`src/r_data/vr_rig.cpp:2288-2296`, `src/r_data/models.cpp:1865-1872`).
- Hands were done properly. Another player's hands come from his own replicated pose
  (`src/r_data/vr_avatar_pose.cpp:2011-2017`, `:2110`).
- A comment above the heading code admits it: "until then a second body would share this one's heading, which is wrong
  but invisible because no second body exists yet" (`src/r_data/vr_rig.cpp:1519-1521`). The mod does spawn a second body.
- `docs/FEATURES.md:118` says the helmet is "the head everyone else sees — in a mirror, and in co-op".

**What a player would see:** a friend's torso inside your own, arms reaching away to where he really is. Where he stands,
nothing, because the mod hides his marine sprite too (1.4). An actor's own place still decides whether it is drawn, so it comes
and goes as the spot where he stands comes into view.

This is drawing only. It cannot put two machines out of step. `02` reports the same fault from the engine side.

### 7.2 The mirror may show you with no head and no helmet

By reading. One look in the mirror settles it.

- The head is hidden when the frame is "for your own eyes". The test is `r_viewpoint.camera == bodyOwner`
  (`src/r_data/vr_avatar_pose.cpp:3222-3223`).
- `r_viewpoint` is the main view. The mirror picture is drawn with a separate local viewpoint
  (`src/rendering/hwrenderer/hw_entrypoint.cpp:786-788`), and `r_viewpoint` is only set later, for the main view (`:817`).
- So while the mirror is being drawn, `r_viewpoint` still holds your own eyes from the frame before. The test says "own
  eyes", and the head goes.
- The comment beside the test says the opposite: "a mirror -> camera is the mirror's own actor -> draw"
  (`src/r_data/vr_avatar_pose.cpp:3215`).

The torso look-down fade uses the same test (`src/r_data/models.cpp:803`), so it would show in the mirror too.

### 7.3 Running `genbodies.py` breaks the mod

Run once on a scratch copy. The real mod was not touched.

- The README's build steps start with it (`rs_avatar/README.md:132`).
- It stops with "REFUSING TO RUN" and "NOTHING HAS BEEN WRITTEN". Checksums before and after say otherwise:
  `zscript/avatar/bodies.zs` had already been rewritten, without `RSA_LillwasaDoomguy`.
- `MODELDEF.txt:47` still names that class, and the engine treats an unknown class there as a fatal error
  (`src/r_data/models.cpp:5167-5170`).

**What a player would see:** the game does not start. Cause: "lillwasa_doomguy" is on the retired list
(`rs_avatar/genbodies.py:147`) and still in `MODELDEF.txt`, `CVARINFO.txt:68-69` and `MENUDEF.txt:9`.

### 7.4 The menu offers a body that is not there

`MENUDEF.txt:9` lists "Lillwasa Doomguy". `VRAVATAR.txt` has five bodies and he is not one. Picking him removes your body
and prints a red line in the console, which you cannot read in a headset. The comment in the same file explains exactly
why this must not happen (`MENUDEF.txt:16-18`).

### 7.5 "Pull it to your hand" is sold and switched off

`rs_avatar/README.md:116` and `GRAB.md` describe the distance grab. Two things turn it off: the three grab handlers are
not in `MAPINFO.txt`, and `VRGRAB.txt:79-80` clears every rule and denies the rest. The engine half still runs every tic
for every player and finds nothing. 931 lines of grab script are still compiled into the pack.

### 7.6 RS_Avatar cannot load in a game without an ExplosiveBarrel

`rs_avatar/zscript/grab/rules.zs:639` names the class directly. ZScript refuses to compile a file that names a class the
game does not have. The code that names it does not even run (7.5). The copy of this mod that lives in the Selaco repo
already has the fix, along with a second one for finding the empty hand. This repo has neither.

### 7.7 Fit mode is god mode for anyone in a netgame

Starting any fit makes the player invulnerable and invisible to monsters (`rs_avatar/zscript/avatar/fitmode.zs:138-139`).
It is started by a net event that anyone can send (`:610-616`). Nothing checks for a netgame. It stays in step on every
machine. It is a cheat, not a desync. It also starts when the body is set to "Off", because the test looks for an empty
name and "Off" is the word `none` (`fitmode.zs:105`, `MENUDEF.txt:5`).

### 7.8 "Move the gun in my grip" can never start, and would be unsafe if it did

The menu row (`MENUDEF.txt:66`) needs a weapon prop with `VRRigRole 2` (`fitmode.zs:216`). Nothing in RS_Avatar,
RS_Ballistics or the engine's own scripts makes one. So the row always answers "no weapon prop is being drawn in that
hand".

If a gun pack did set role 2, this would be a **RISK**. Each machine decides whether the prop was found with its own
`vr_control_scheme` (`fitmode.zs:207`), and the answer decides whether the player becomes invulnerable. Two players with
different control schemes would disagree about who can be hurt.

### 7.9 Smaller things

| What | Evidence | What you would see |
|---|---|---|
| The engine uses **your** `vr_avatar_headless` for **every** body, while the mod uses each owner's for the helmet | `src/r_data/vr_avatar_pose.cpp:269`, `:3657`; `handler.zs:233` | A friend with no head and no helmet, or with both |
| "Draw the avatar's joints" does nothing | `vr_avatar_debug` has no reader; joints are `vr_rig_debug` 2 (`src/r_data/vr_rig.cpp:1362`) | A dead menu row |
| "Draw the hand axes" is not remembered | `vr_rig_debug` is not saved (`:547`) | Off again next start |
| Holding the sticks for a menu has numbered holders on paper, so two menus cannot let go for each other. The script call drops the number, so they all share one | `wadsrc/static/zscript/doombase.zs:1322` takes a claim; `src/scripting/vmthunks.cpp:8470-8482` reads only the first value; the numbered version (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1886`) has no other caller | Close a weapon wheel during fit mode and the sticks walk you again |
| Fit mode saves on every tic while you are fitting | `fitmode.zs:539` | Each save is one more setting message to every player |

### 7.10 Documents that disagree with the code

Files in the left column are in `rs_avatar/` unless they start with `src/`.

| Document says | Code says |
|---|---|
| `README.md:141`: the current handoff is UZDXREMA `HANDOFF_AVATAR_2026-11-11.md` | No such file on `main` |
| `README.md:106` "Rings glow faintly all the time", `HOLSTERS.md:64` "faintly always" | `look.zs:9-14`: nothing shows until a hand is near |
| `HOLSTERS.md:5` "written, not compiled, not run" | `look.zs:9` quotes the owner's words from the headset, dated 2026-11-13 |
| `HOLSTERS.md:191` lists the ammo arc as not built | Built, `look.zs:320-353` |
| `README.md:28` "empty means no body at all, and then nothing is spawned, drawn or hooked" | The handlers always run. "Off" is the word `none`. Empty prints an error (`handler.zs:70-87`) |
| `README.md:116` and `GRAB.md`: pull a thing to your hand | Off (7.5) |
| `HOLSTERS.md:11`, `:118`, `:123`, `MAPINFO.txt:5`: engine `docs/plans/holsters/...` | There is no `docs/plans` on `main` |
| `handler.zs:16` "Not serialized" | The arrays are not marked `transient`, so they are saved. Harmless |
| `handler.zs:47-48` others "stand in their rest pose" | They are posed from replicated hands (7.1) |
| `src/r_data/models.cpp` and `hw_sprites.cpp:1163` say a user setting cannot be read with `FindCVar` | The avatar code reads `vr_avatar` and others that way throughout (2.1) and works for the local player |

`VR_BODY_CODER_HANDOFF.md` and `HANDOFF_2026-10-28.md` describe an older state. The five tools in
`rs_avatar/reference/tools/avatar/` are **not** stale: byte for byte the same as the engine's `tools/avatar/`. The grip
and Blender tools were not compared.

---

## 8. Doubles and leftovers

### 8.1 Doubles

| Two things | Which one wins |
|---|---|
| `vr_avatar_fullbody` (mod) and `vr_avatar_ownbody` (engine) | `fullbody`, when on |
| Distance grab and the VR toolkit's grab | The toolkit, because the distance grab has no rules here. See `04` |

### 8.2 CUT? candidates in the mod

None of these is engine code. Two kinds of evidence each. The first row is about the pack only, not the repo.

| Item | Evidence 1 | Evidence 2 | Size |
|---|---|---|---|
| `models/avatars/hands_only/`, **from the pk3 only** | No script, `MODELDEF` or `VRAVATAR` line names it | It is source material: `rs_avatar/README.md:47` and `reference/README.md:8` call its `hand_final.fbx` the only source of every hand pose, and the engine's tools read it (`tools/avatar/gen_avatarhands.py:15`, `tools/avatar/twohand_preview.py:42`). `pack.py` packs it anyway. **Keep the folder** | 34 MB |
| `models/avatars/doomslayer_lowpoly/` | Retired list, `genbodies.py:147` | Not in `VRAVATAR.txt` | 72 KB |
| `lillwasa_doomguy` everywhere | Retired list, `genbodies.py:147` | Not in `VRAVATAR.txt` | 1.8 MB, one class, one `MODELDEF` block, 2 settings, 1 menu row |
| `vr_avatar_debug` and its menu row | No reader in the mod | No reader in the engine | 2 lines |
| `vr_mirror_up` | No reader in the mod | No reader in the engine | 1 line |
| `OptionValue "RSAHidePoint"` | No menu row uses it | Its setting is gone | 5 lines, `MENUDEF.txt:149-153` |

`zscript/grab/` (931 lines) is **not** a cut candidate on this evidence. It is parked, and the mod's `MAPINFO.txt` calls
it "the grab lane's decision".

### 8.3 In the engine

Only one part of the contract looks cuttable: **the distance pull**.

| Item | Evidence 1 | Evidence 2 | Size |
|---|---|---|---|
| The pull half of `VRGrab` | RS_Avatar does not register its handlers (`rs_avatar/MAPINFO.txt:17`) | RS_Avatar's own rule file clears every rule (`rs_avatar/VRGRAB.txt:79-80`), and no other mod read here calls it | Most of `src/playsim/p_vrgrab.cpp` (1,399 lines). The weights and "is this hand busy" must stay |

**One catch.** Without RS_Avatar there is no `VRGRAB` lump, and the engine then uses a built-in table that allows pickups and barrels
(`src/playsim/p_vrgrab.cpp:162-184`, `:283-288`). So in an ordinary mod a hand can lock on to a thing far away, nothing ever pulls it, and the
hand counts as busy to the toolkit's own grab (`src/playsim/p_vrtoolkit.cpp:523`). By reading, cutting the pull would fix that.

**It cannot go by itself.** RS_Avatar still compiles its three grab files (`rs_avatar/zscript.txt:22-24`), and they name `VRGrab` throughout, so RS_Avatar
would stop loading. The engine's own Fitting Room calls it too (`tools/fittingroom/pk3/zscript/rsfit/room.zs:677`, `:803`). `04` lists what goes together.

Report `04` owns that code and has the last word. The uncalled script functions in 2.2 are UNKNOWN until the BD22 VR gun
pack is searched. Everything else in this report is CORE.

---

## 9. Not settled

| Question | What would settle it |
|---|---|
| Is a friend's body really drawn on you (7.1)? | Two players, one screenshot each |
| Is your head missing in the mirror (7.2)? | Open the mirror once |
| Are the uncalled script functions used by the BD22 VR gun pack (2.2)? | That pack |
| Do `VRHANDPOSE.rsq`, `VRHANDS.rsq` and `VRWEAR.rsq` still match the gun pack in use? | They were made from version 2.0.4e. Compare with the pack loaded today |
| Do the copied grip and Blender tools still match the engine's? | Compare the two folders |
