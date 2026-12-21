# 03. Hands, fingers and holding things

**Engine:** REMA `main` at `1f598f452a`. **Question:** how does a hand end up where it is, shaped the way it is, and
holding what it holds: yours and another player's? Which of the several finger and grip systems wins, and who uses each?

**How it was done.** Every engine file named here was opened and read, and RS_Avatar's own files were searched for the
names it uses. A second reader went over it afterwards (`checks/03_check.md`). **Nothing here was run.** No build, no headset, no two-machine test. Numbers that came from running
something are marked as the file's own.

**What counts.** This is a teardown of the engine. A part is protected if RS_Avatar needs it, netplay needs it, or
ordinary Doom mods would stop running without it. Whether one of the games uses a part was not checked and is not used as
a reason here, so a CUT? below may still need a fix in a game later.

**Short file names.** A name with no folder means: `pose.cpp`, `vr_avatar_pose.cpp`, `vr_rig.cpp`, `vr_avatar.cpp`,
`vr_grasp.cpp`, `vr_qvrhands.cpp`, `vr_posebench.cpp`, `vr_weight.cpp`, `vr_handpose.cpp`, `models.cpp` in `src/r_data/`;
`p_*.cpp` and `rs_twohand.cpp` in `src/playsim/`; `vk_openxrdevice.cpp` in `src/common/rendering/vulkan/stereo3d/`;
`hw_vrmodes.cpp` in `src/common/rendering/hwrenderer/data/`; `hw_weapon.cpp` in `src/rendering/hwrenderer/scene/`.

Neighbours: the body, arms and wrists are in `02_BODY.md`; controller tracking is in `01_VR_RUNTIME.md`; holsters,
grabbing, punching and shields are in `04_HOLSTERS_GRAB_GUARD.md`; how hands travel in a netgame is in `05` and `06`.

---

## In plain words

1. Your fingers can get their shape in **six different ways**. They are stacked on top of each other, not switched. The
   list of which one wins is in section 1. It is the most useful page here.
2. With your avatar and your RSQ guns, each gun already comes with its own hand. The engine hides that hand and puts
   your avatar's hand in exactly the same place. This is the best-looking path. It works on four of your five bodies.
3. With other guns, a piece of Quake VR works out where each finger touches the gun and stops it there. It lives in a
   separate file next to the game. If that file is missing, the game still runs and the fingers look simpler.
4. **Other players' hands look simpler than yours.** They hold everything with one basic grip. If a friend is
   left-handed, his hands and gun are in the right places, but you see him with his arms crossed to reach them.
5. **Guns have weight, and it is switched on.** A big gun lags behind when you swing it. The gun moves but your hand does
   not, so a heavy gun can slide out of your fist while you speed up or slow down. On paper that is a finger's width for a
   pistol and more than a hand's width for the BFG. RSQ guns do not have the problem.
6. Bullets always go where the gun you see is pointing, even when weight or a second hand has moved it.
7. **Grabbing the barrel with your other hand may also switch your gun.** Out of the box, that same squeeze is the
   "previous weapon" button. Squeeze both grips and it opens the map instead. If you have changed your buttons, you will not
   see this.
8. The menu has a switch called TWO-HANDED WEAPONS. It does nothing. The one under it, SUPPORT HAND, is the real one.
9. Your avatar comes with 113 hand shapes made for your guns. They load, but the engine asks for them under a slightly
   different name, so none is ever picked. You only notice on the fifth body, or if you play left-handed.
10. Nothing on this page makes two players' games disagree. A few values are a trap for anyone writing a mod, and they
    are listed in section 15.
11. **What could go:** about 5,000 lines, in eight pieces that your avatar and online play never touch. Two of those pieces
    work and were made for one game. Two others hang together and must go as a pair. Section 16 has the list.

---

## The table

| § | Feature | What it does | Who needs it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1, 2 | Finger poses (named bends and turns) | Shapes a hand round a gun, a magazine, a slide | RS_Avatar | Yes, whenever a body is worn | LOCAL | Small: once a frame, 30 joints | Quake VR solver, worn fingers | CORE |
| 3 | Mod's own hand takeover (`VRHANDS`) | Finds the gun mod's hand model, hides it, puts the body's hand there | RS_Avatar | Yes (`vr_avatar_mod_hands`) | LOCAL | Small | Recorded seats, `vr_gun_anchor` | CORE |
| 3 | Worn fingers (`VRWEAR`, `VRWEARFIT`) | Copies the mod hand's bones onto the body's fingers | RS_Avatar, right hand, 4 bodies | Yes (`vr_avatar_wear`) | LOCAL | Small | Named poses, Quake VR solver | CORE |
| 4 | Quake VR hands (DLL) | Closes fingers on the gun's real surface | RS_Avatar, wherever worn fingers do not reach | Yes (`vr_qvrhands`), if the DLL is beside the exe | LOCAL | The one real cost here; see §4 | The older solver | KEEP |
| 4 | Older in-tree solver | The same idea, MD3 guns only | Only runs when the DLL is missing or cannot do that gun or hand | On, but shadowed | LOCAL | Nothing while shadowed | Quake VR hands | CUT? |
| 5 | Posebench and the fitting room | Hang a gun in the air, put your hand on it, record it | A desk tool for fitting RS_Avatar hands | Off until opened | Solo tool; what it saves is COMMAND | None | `VRGUNFIT`, old `vr_fit_wpn_*` | KEEP |
| 5 | Gun seats (`p_vrgunseat`) | Makes the recorded seat move the shot too, on every machine | Netplay, once a seat is recorded | Yes, does nothing without a seat | COMMAND then SYNCED | None without a seat | `VRGUNFIT` | CORE |
| 5 | Gun fit (`VRGUNFIT`) | Grip point and size per gun | RS_Avatar | Yes | SYNCED (lump data) | None | Seats | CORE |
| 6 | Support hold (`vr_support_mode`) | Off hand on the barrel steadies and steers | Works in any mod with a gun | Yes, hold the grip | COMMAND (it moves the hand before it is sent) | None | `RSTwoHand` | KEEP |
| 6 | Virtual stock | Steadies a shouldered gun while two-handing | Same | Yes | COMMAND | None | - | KEEP |
| 6 | `RSTwoHand` (`rs_twohand.cpp`) | A two-hand hold that script drives | One game's gun pack, by its own comment | Off until script calls it | COMMAND for the aim, LOCAL for the state | None | Support hold | MOVE OUT |
| 7 | Weapon weight (`vr_weight`, `vr_heavy`) | A gun lags, droops and kicks by its weight | Works in any mod with a gun | **Yes** | COMMAND | Small | - | KEEP |
| 8 | Hand tracking fingers | Real fingers when the controllers are down | RS_Avatar, on a headset that tracks hands | Yes, if the runtime offers it | LOCAL fingers; pinch and fist are COMMAND | Small | - | KEEP |
| 9 | World-space weapons | The gun is a thing in the world, seen in mirrors and by others | RS_Avatar, netplay | Yes | LOCAL drawing of SYNCED poses | Extra gun draws | - | CORE |
| 9 | Follow-hand props | An actor drawn stuck to a hand | Gun packs, by RS_Ballistics' own comment. The packs were not read | When a script asks | LOCAL | Per prop | - | UNKNOWN |
| 9 | Hand anchors (`HandAnchorProp*`) | Puts the body's hand on a wheel, yoke or lever | Nothing protected | When a script asks, plus `vr_gun_anchor_hand` | LOCAL | None | Mod hand takeover | CUT? |
| 10 | Shot origin and aim | Shots start at the hand and go where it points | Netplay, every mod in VR | Yes | SYNCED from COMMAND | None | - | CORE |
| 11 | Another player's hands | Draws his arms, fingers and gun from his command | RS_Avatar in co-op | Yes | LOCAL drawing of SYNCED poses | Per player | - | CORE |
| 12 | Live hand drives (`model_handdrive`) | A slide or lever follows the hand at display rate | No caller found | When a script asks | LOCAL | None | The joint drive in `02` §20 | CUT?, only together with the joint drive |
| 12 | One-model hand skeleton (`vr_handpose`) | Finger joints for one hand model that no longer ships here, and the hand frame for follow-hand modes 3 and 4 | One game's pack, by the engine's own comments | Never without its actors or those modes | LOCAL | None | Named poses | MOVE OUT |

What the words mean: CORE, KEEP, MOVE OUT, CUT?, UNKNOWN and the netplay classes are in `docs/teardown/README.md`.

---

## 1. Which system wins (default settings)

This is the order the code runs in, not the order it was written in. Where two rows both apply, the lower one in each
list has already been overwritten.

**Two questions are answered separately:** where the hand goes, and what the fingers do. They have different winners.

### 1.1 Where the hand is placed (your own body, a body worn)

| Order | Rule | When it applies | Cite |
|---|---|---|---|
| 1 | On the pose bench: the controller, nothing else | The bench is open and that hand is free | `src/r_data/vr_rig.cpp:1058` |
| 2 | A script's prop anchor (wheel, yoke) | The script set `HandAnchorPropMain/Off` **and** `vr_gun_anchor_hand` is on (it is off, and is never saved) | `src/r_data/vr_rig.cpp:1075-1080`, `src/r_data/vr_avatar_pose.cpp:109`, `vr_avatar_pose.cpp:2176` |
| 3 | **The gun mod's own hand model** | `VRHANDS` names the hand frame drawn on that layer, and the body has a grip socket | `src/r_data/vr_rig.cpp:1055-1060`, `src/r_data/vr_avatar_pose.cpp:2176-2178` |
| 4 | The controller's grip | Everything else | `src/r_data/vr_avatar_pose.cpp:2229-2232` |
| then | The arm may not reach further than its length, unless it holds a gun | `vr_gun_full_reach` on | `src/r_data/vr_avatar_pose.cpp:2293-2294` |
| then | A wall stops the hand; the gun moves with it | `vr_hand_wall` on, only for rule 4, never for another player | `src/r_data/vr_avatar_pose.cpp:2455`, `src/r_data/models.cpp:3400-3409` |

A recorded gun seat does not move the hand. It moves the *gun* to the hand (`src/r_data/vr_posebench.cpp:477-500`).

### 1.2 What the fingers do: the precedence table

Read each column from the top. The first row that applies is the winner for the fingers it names.
File is `src/r_data/vr_avatar_pose.cpp` (written `pose.cpp`) unless another is named.

| Rank | Main hand holding a gun | Support hand (off grip held, main hand has a gun) | Empty hand | Another player's hand |
|---|---|---|---|---|
| **1** | **Worn fingers.** All five, off the mod hand's bones. Right hand only; needs `VRWEAR` and `VRWEARFIT` rows. `pose.cpp:2607-2677` | **Quake VR solve**, all five, on the *other* hand's gun. A finger that met nothing keeps rank 2. `vr_grasp.cpp:194-200` | **A script's grip claim**: `hold_magazine`, `_round`, `_shell`, `_inserting`, `_forend`, `_foregrip`, `_slide`. `pose.cpp:812-829` | **`grip_<his gun's class>`** if a pack ships it, thumb included; the index too if it has a `_fire` twin. `pose.cpp:498-523` |
| **2** | **A grip recorded on the bench**, all five. Main hand only. `vr_qvrhands.cpp:757` | **`hold_support_<gun class>`**, recorded or shipped. `pose.cpp:855` | **Hand tracking**, all five, when the controller is down. `pose.cpp:619-626` | **`gun_grip`**, for any weapon at all, fists included. `pose.cpp:501-515` |
| **3** | **Quake VR solve**: thumb and three fingers, only those that touch the gun. Never the index in play. `vr_grasp.cpp:204`, `vr_qvrhands.cpp:905` | **`hold_support`**, then `offhand_weapon_grip`. `pose.cpp:829` | **The controller**: grip closes three fingers, trigger bends the index, the thumb goes by what it rests on. `pose.cpp:613-617`, `pose.cpp:642-656` | **His controller**: grip, trigger and thumb from his command. `pose.cpp:484-497`, `vr_rig.cpp:914-925` |
| **4** | **Older solver**, only if rank 3 could not run or gave up on this gun; MD3 guns only. `vr_grasp.cpp:204-400` | **The controller or tracking** | | |
| **5** | **Named pose**: `grip_<gun class>`, else `grip_<mod hand pose>`, else `gun_grip`. `pose.cpp:690-721` | | | |
| **6** | **The trigger** (or the tracked index) bends the index, unless the pose has a `_fire` twin. `pose.cpp:617-622`, `pose.cpp:750-763` | | | |

Under all of it, every change is eased over a few frames (`pose.cpp:600`, `pose.cpp:884`, `pose.cpp:915`).

Three things follow from this table:

- **"Support" is a loose word.** Any squeeze of the off grip while the main hand has a weapon counts, at any distance
  (`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:5103-5117`). Squeeze the off grip with your arms wide apart
  and the hand still takes a support shape. The *aim* only follows when the hand is along the barrel (§6).
- **A finger is owned one at a time in rank 3.** Quake VR's answer for the middle finger can sit beside the named pose's
  answer for the little finger.
- **The off hand holding its own gun** follows the main-hand column, except that a grip recorded on the bench is not
  used for it in Quake VR form (`src/r_data/vr_qvrhands.cpp:757`, `hand == 0`).

### 1.3 What that means for what you actually play

| Setup | Hand placed by | Main-hand fingers from |
|---|---|---|
| RS_Avatar + RSQ guns, right-handed, one of the four fitted bodies | Mod hand | **Worn fingers.** Quake VR does not run on that hand (`vr_avatar_pose.cpp:2719`, `!worn`) |
| Same, `pechenko_doomslayer` | Mod hand | Quake VR where a finger touches; `gun_grip` under it. The 113 fitted `rsq_` poses miss (§15, item 4) |
| Same, left-handed | Mod hand | Same as the row above: worn fingers are written for the body's right side only (`vr_avatar_pose.cpp:2607`) |
| RS_Avatar + a mod with model guns and no `VRHANDS` rows | Controller | Quake VR, over `gun_grip` |
| RS_Avatar + ordinary Doom sprite guns | Controller | Controller only. A flat sprite is not "held" (`src/r_data/vr_rig.cpp:2108`) |
| REMA with no RS_Avatar | No hands are drawn. The gun mod's own hands show if it has them | - |

### 1.4 Who counts as "holding a gun"

The engine asks once a frame, before the arm is posed: does any weapon layer of yours draw with a **model**
(`src/r_data/vr_rig.cpp:2091-2114`)? RSQ guns sit on overlay layers and still count, because every layer is looked at
(`vr_rig.cpp:2099-2111`). A layer belongs to the off hand if its owner is the off-hand weapon or its number is in the off-hand
range (`vr_rig.cpp:2106`).

Props placed by script (rig role 2) say so themselves while being drawn (`vr_rig.cpp:2613-2628`), and the note
only lasts for the same frame (`vr_rig.cpp:2182`). If the body is drawn before the prop, the hand would read as empty that frame.
The order was not traced; see §17.

---

## 2. Named finger poses

A pose is a name plus, for each finger and joint, either a bend (0 open to 1 folded) or a full turn. The engine ships
50 names in `wadsrc/static/vrhandpose.txt` (1,682 lines): `gun_grip`, `melee_grip`, `offhand_weapon_grip`, eight
`grip_<type>` with seven `_fire` twins, the `hold_*` set, and a group of `fbx_*` shapes. How each finger bends is in
`wadsrc/static/vrhandcurl.txt`; if that file is broken the engine refuses the whole table and says so
(`src/r_data/vr_avatar.cpp:192-195`, `vr_avatar.cpp:273`).

Any pack can add poses with a `VRHANDPOSE` lump. Lumps are read after the engine's table and the last line for a pose
and finger wins (`src/r_data/vr_avatar.cpp:127-136`). A pose with only bends leaves the thumb on the controller; the
thumb is posed only when the pose gives it a full turn (`src/r_data/vr_avatar_pose.cpp:724-742`).

**What is reachable and what is not.** A gun drawn on a weapon layer passes only two names: its class, and the pose
named after the mod's hand model (`src/r_data/vr_rig.cpp:2109-2112`). It never passes its own `VRGripPose` property.
So the engine's `grip_pistol`, `grip_shotgun`, `grip_rifle` and the rest, and `hold_support_shotgun` and its family, are
never picked for a gun on a weapon layer. They work only for a prop actor with rig role 2 and `VRGripPose` set
(`vr_rig.cpp:2628`). Neither the engine's scripts nor RS_Avatar ever make one.

**Netplay:** LOCAL. Nothing in game logic reads a finger.

## 3. The gun mod's own hand (`VRHANDS`, `VRWEAR`)

Many VR gun mods draw a hand fixed to each gun. With RS_Avatar you wear a body with hands of its own, so there would be
two. This is how REMA picks one.

1. While drawing each weapon layer, the engine looks the model file and frame up in the `VRHANDS` list
   (`src/r_data/models.cpp:3323-3340`). RS_Avatar ships 113 rows for the RSQ hand (`rs_avatar/VRHANDS.rsq`).
2. On a match it records where that hand sat, measured against the controller, and does **not draw it** (`models.cpp:3335-3336`).
3. Next frame, your body's hand is put on that spot (`src/r_data/vr_rig.cpp:1055-1060`,
   `src/r_data/vr_avatar_pose.cpp:2222-2227`). The gun and the hand hang off the same matrix, so they cannot separate.
4. The gun is sized about the grip. If a `VRGUNFIT` lump is loaded its `size` is used (RS_Avatar: 0.90), else
   `vr_avatar_mod_hands_scale` (0.72) (`src/r_data/models.cpp:3079-3087`, `models.cpp:3098-3110`).
5. If the hand frame also has a `VRWEAR` row, and the body has `VRWEARFIT` rows, the body's fingers are laid on the mod
   hand's finger bones (`src/r_data/vr_avatar_pose.cpp:2607-2677`).

It works from the second frame a gun is up, since it uses last frame's measurement.

| Lump | Shipped by | What a row says |
|---|---|---|
| `VRHANDS` | RS_Avatar, 113 rows | Hand model, frame, side, then the wrist and four knuckles (15 numbers) |
| `VRWEAR` | RS_Avatar, 113 rows | Hand model, frame, side, then 15 bones (180 numbers) |
| `VRWEARFIT` | RS_Avatar, 4 bodies | How one body's finger joint sits on the mod hand's bone |
| `VRHANDFIT` | RS_Avatar, 1 body | Longer or shorter fingers: `fingers "doomslayer_default" 1.25` |
| `VRBODYSOCKET` | Nobody | A body's grip point. Your own recorded socket beats it; the measured one loses to it (`src/r_data/vr_avatar.cpp:1101-1130`) |

**Limits.** Worn fingers are for the body's right side only (`src/r_data/vr_avatar_pose.cpp:2607`).
`pechenko_doomslayer` has no `VRWEARFIT` rows, so it uses §4 instead.

**Without RS_Avatar** none of this runs: the list is empty (`src/r_data/models.cpp:3327`) and the mod's own hand is drawn.

## 4. Quake VR hands, and the older solver under it

### What it is

`libraries/quakevr_hands` is Vittorio Romeo's own Quake VR hand code, unchanged, compiled into its own file:
`qvrhands.dll` (913,541 bytes) or `libqvrhands.so` (597,400 bytes). The wrapper is 305 lines
(`libraries/quakevr_hands/qvrhands.cpp`); the vendored source beside it is 701 files and about 130,000 lines. It is a
separate file because it only builds with Clang and REMA builds with Visual Studio
(`libraries/quakevr_hands/README.md:24-28`).

### How it loads

- The build copies the file next to the exe (`src/CMakeLists.txt:1732-1741`).
- It is loaded the first time a hand needs it, from the exe's folder first, then the system path
  (`src/r_data/vr_qvrhands.cpp:96-112`).
- If it is missing, lacks a function, or is the wrong version, the console says so once and the older solver runs
  (`vr_qvrhands.cpp:106-135`). Play goes on.
- `vr_qvrhands_info` prints which one is in use and, if not this one, why (`vr_qvrhands.cpp:979`).

### What it does each frame

It is given the triangles of the gun you hold and the body's hand, and answers with how far each finger closes.

- **Trigger finger:** left alone in play; only the bench closes it (`src/r_data/vr_grasp.cpp:204`).
- **Fingers that meet nothing** keep the named pose (`src/r_data/vr_qvrhands.cpp:899-905`).
- **The palm** may slide up to 3 cm to sit on the grip (`vr_qvrhands_palm`, `vr_qvrhands.cpp:50`, `vr_qvrhands.cpp:780-783`, `vr_qvrhands.cpp:878-893`). The gun does
  not move, so the shot does not either.
- **Changes** are eased over about 0.12 s (`vr_qvrhands.cpp:851-872`).
- **A solve is kept** while the gun stays within 2 mm and about 1 degree in the hand (`vr_qvrhands.cpp:634-641`, `vr_qvrhands.cpp:786`).

**Cost.** The library's README gives its own numbers: 5 to 7 ms for a solve with the palm free, 1.3 to 2 ms with it
fixed (`libraries/quakevr_hands/README.md:43-44`). Those are that file's numbers from a test bench, not measured here. A
kept solve skips this. A gun whose parts move in the hand (a cycling slide) rebuilds its shape and solves again
(`src/r_data/vr_qvrhands.cpp:555-625`), so the cost lands on the frames where you fire or reload. At 90 Hz a frame is
11.1 ms. This is worth measuring in a headset before anything else on this page. RS_Avatar with RSQ guns does not pay
it on the right hand, because worn fingers skip the solve (§1.3).

**State of testing, in its own words:** the Windows DLL crashed on its first real run, was fixed, and is "Not yet run on
Windows after the fix" (`libraries/quakevr_hands/README.md:61`).

### Licence

GPLv2 file in `upstream/LICENSE.txt`. The README records that the author said yes to "GPLv2-or-later" on 2026-11-13
(`libraries/quakevr_hands/README.md:7-11`), which is what lets it sit beside GPLv3 code. The engine README credits him
(`README.md:215-216`). `docs/licenses/` has no entry for it. The yes exists only as a line in a README; keep the
message itself somewhere safe.

### The older solver

`src/r_data/vr_grasp.cpp` (401 lines) has two jobs. Lines 1-204 are the front door that everything goes through; that
part stays. Lines 206-400 are an earlier, shorter port of the same idea that reads MD3 meshes only (`vr_grasp.cpp:55`). It runs only
when the library is off, missing or refuses. The support hand has no older version at all: without the library it uses
the `hold_support` pose (`vr_grasp.cpp:194-200`).

## 5. Fitting a gun to a hand

Three generations exist. All three still compile; one is dead by default.

| Generation | What you do | Moves the gun you see | Moves the shot | State |
|---|---|---|---|---|
| Fit strings `vr_fit_wpn_<class>` | Fit mode in RS_Avatar | Only for role-2 props with `vr_rig_hold_weapons`, or with `vr_gun_anchor` | No | Both switches off (`src/r_data/vr_rig.cpp:1439`, `src/r_data/models.cpp:345`) |
| `VRGUNFIT` lump | Write a row: grip point per gun, one size per pack | Yes, the size | Yes, the muzzle | **On** |
| Posebench seat | Hang the gun, put your hand on it, save | Yes | Yes, on every machine | **On** once recorded |

### The pose bench (`src/r_data/vr_posebench.cpp`, 824 lines)

The gun hangs still in the air. You put your hand on it the way you would hold it. It saves where the gun sits in your
hand (the *seat*) and the shape of your fingers. Your other hand's stick can nudge a finger
(`vr_posebench.cpp:400-452`, `vr_posebench_fix`).

- Console: `vr_posebench`, `vr_posebench_cancel`, `_save`, `_hold`, `_clear` (`vr_posebench.cpp:555`, `vr_posebench.cpp:725`, `vr_posebench.cpp:738`, `vr_posebench.cpp:750`).
- Rooms: `tools/fittingroom` is a small map that drives the bench through `VRAvatarTable.BenchBegin` and friends
  (`wadsrc/static/zscript/doombase.zs:3305-3316`, `tools/fittingroom/pk3/zscript/rsfit/engine.zs:4-9`).
- It refuses to open in a netgame when a script asks (`src/r_data/vr_posebench.cpp:680`). The console command has no
  such check (`vr_posebench.cpp:555`). The bench only changes what is drawn while open, so this is untidy rather than dangerous.
- Saved to your ini and to `vr_posebench.txt` in the format a pack can ship.

### Seats in the game itself (`src/playsim/p_vrgunseat.cpp`, 403 lines)

A seat that moved only the drawing would make the shot leave from the wrong place. So your machine sends each seat to
everyone as a net message (`DEM_VRGUNSEAT`, received at `p_vrgunseat.cpp:123`), as whole numbers, and every machine moves your hand's
aim by it (`ComposeAttack`, `p_vrgunseat.cpp:213`). It is saved in savegames and the late-join snapshot (`p_vrgunseat.cpp:233`). Your machine resends
when the ini changes, at most four rows a tic (`p_vrgunseat.cpp:374`).

`tools/fittingroom/README.md` says "Local drawing only. Nothing here touches the game simulation". That was true before
seats. It is not true now (`src/playsim/p_vrgunseat.h`, `src/playsim/p_vrgunseat.cpp:213`).

### `VRGUNFIT` (`src/playsim/p_vrgunfit.cpp`, 122 lines)

```
size 0.90
gun "BFG10k" 3.00 4.71 -6.10
```

One size for the pack, and where each gun's grip is, in centimetres. The drawing and the shot read the same lump, so
they agree on every machine that loaded the same files. Shipped by RS_Avatar (`rs_avatar/VRGUNFIT.rsq`).
`vr_gunfit_check` compares the lump against the drawn guns at the desk
(`src/r_data/models.cpp:3348`).

## 6. Two hands on one gun

There are two systems, and one steps aside for the other.

### The engine's support hold

All of it is in `src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp`.

| Step | What happens | Cite |
|---|---|---|
| Take | Off grip held, off hand between 0.15 m and the gun's length + 0.29 m away, and near the barrel line (cone 0.955) | `vk_openxrdevice.cpp:5243-5257`, `vk_openxrdevice.cpp:5295-5305` |
| Feel | A click and a short buzz | `vk_openxrdevice.cpp:5315-5337` |
| Aim | The gun turns to point through your off hand, eased in | `vk_openxrdevice.cpp:5351-5476` |
| Shoulder | If the gun is near your shoulder, half of the aim is drawn from the shoulder | `vk_openxrdevice.cpp:886-895` |
| Hand | The off hand is pinned to the gun; it slides back only on a part that slides | `vk_openxrdevice.cpp:5538-5634` |
| Let go | Release the grip. Distance does not break it | `vk_openxrdevice.cpp:5283-5288` |

`vr_support_mode`: 0 off, 1 automatic, 2 automatic with a button to let go, **3 hold the grip (default)**, 4 toggle
(`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1024`).

A script can say "that hand is busy" with a grip claim (a magazine, a round, a slide), and the hold lets go
(`vk_openxrdevice.cpp:5259-5276`). Forend, foregrip and support claims do not block it.

In single player it also sets the old Doom flag for a steadied weapon (`src/playsim/p_pspr.cpp:773-776`), which stops
the off hand from firing (`p_pspr.cpp:1135`).

**Netplay:** the aim is changed before your hands are put in the command, so everyone gets the result. COMMAND.

### `RSTwoHand` (`src/playsim/rs_twohand.cpp`, 399 lines)

A script says "this player holds this gun in both hands" and gives its own aim rule. While it is engaged the engine's
own hold is switched off (`vk_openxrdevice.cpp:5256`). It also snaps the drawn off hand onto the gun (`vk_openxrdevice.cpp:8676`). Neither
the engine's scripts nor RS_Avatar call it. The comment on its script file calls it a stand-in that draws nothing
(`wadsrc/static/zscript/rs_twohand.zs:3-6`); that is out of date, the full version is in place
(`src/playsim/rs_twohand.cpp:215`, `rs_twohand.cpp:377-380`).

### Settings that do nothing here

`vr_two_handed_weapons` (menu row TWO-HANDED WEAPONS, `wadsrc/static/zscript/ui/menu/remamenus.zs:414`) is read by the
old OpenVR path only (`src/rendering/gl/stereo3d/gl_openvr.cpp:2442`). That path is in the Windows build but nothing uses it
in the headset today (`01`, section 17). `vr_stabilize_distance_inches` and `vr_stabilize_requires_grab` feed a test whose answer is
fixed to "no" (`vk_openxrdevice.cpp:4889-4891`). The classic menu's own comment says the switch "no longer gates
anything" (`wadsrc/static/menudef.txt:2044-2046`).

## 7. Weapon weight

`src/r_data/vr_weight.cpp` (533 lines), after Quake VR. The gun is on a spring to your hand: a heavy gun lags a fast
swing, droops when held in one hand far from the body, and kicks up when fired one-handed. Two hands make the spring
stiffer.

**Where a gun's weight comes from,** first hit wins (`src/r_data/vr_weight.cpp:445-475`): what you recorded
(`weight_<class>`), a `VRWEIGHT` line, the gun's `VRGripPose` type, the stock Doom class it is made from, its slot. So
**nearly every gun in every mod gets a weight**: anything in slots 2 to 7 does, even if nothing else is known about it.

**What it moves.** The hand's published aim, before the command is built (`vk_openxrdevice.cpp:5484-5536`). So the shot,
the drawn gun, the laser and what other players see all move together.

**What it does not move.** The raw grip, which is where the body's hand is drawn (`vk_openxrdevice.cpp:8667-8679`; `xrGripOffset` is only
written at `vk_openxrdevice.cpp:4710-4712`). See §15, item 1.

**How big the gap gets, worked out from the numbers in the file and not measured.** The spring's damping goes by the speed
*difference* between hand and gun (`src/r_data/vr_weight.cpp:233`), so a steady swing closes the gap; it opens while the
hand speeds up, slows down or turns back. For a hard swing (three times gravity) against the arm's spring of 4,000 newtons
a metre (`:49`):

| Gun type | Weight (`src/r_data/vr_weight.cpp:290-296`) | Gap in one hand |
|---|---|---|
| Pistol | 1.5 kg | About 1 cm |
| Shotgun | 3.5 kg | About 3 cm |
| Rifle | 6 kg | 4 to 5 cm |
| BFG type | 15 kg | Over 10 cm, and the barrel also sags 9 degrees (`:39`) |

A gun more than 60 cm behind is put back in the hand (`:27`). Two hands make the spring four times stiffer (`:25`).

There are 19 settings and one menu row, WEAPON WEIGHT (`wadsrc/static/zscript/ui/menu/remamenus.zs:412`). `vr_heavy` and
the 17 numbers are in no menu.

Two tables sound alike and are not: `VRWEIGHT` is for this spring; `MASSDEF` is kilograms for throwing, distance grab
and punching (`src/playsim/p_vrgrab.cpp:251-272`). See report 04.

**Netplay:** COMMAND. The spring runs on your machine; everyone gets the moved hand.

## 8. Real fingers (hand tracking)

`src/common/rendering/vulkan/stereo3d/vk_openxr_handtracking.cpp` (147 lines). When a controller has no pose and the
runtime tracks hands, the hand is used instead: the palm aims, a pinch is the trigger, a fist is the grip
(`vk_openxrdevice.cpp:4254-4264`, `vk_openxrdevice.cpp:4463-4474`, `vk_openxrdevice.cpp:4681-4699`). All five fingers follow yours (`vk_openxrdevice.cpp:4669`,
`src/r_data/vr_avatar_pose.cpp:619-626`).

If a gun is in that hand, the grip pose still wins over your middle, ring and little fingers; only the index stays yours
(§1.2). In a netgame the pinch and the fist travel as trigger and grip. The finger bends do not: another player sees the
three-finger controller version.

The extension is asked for when the headset session is created, so switching `vr_hand_tracking` on needs a restart to
take full effect if it was off at start.

## 9. How a gun is drawn

**World guns** (`vr_weapons_world`, on, `src/r_data/models.cpp:2954`). Your own model guns use the world's depth, so a
wall hides a gun pushed into it. Every player's model guns are also drawn inside the world at that player's hand, which
is how you see a friend's gun and your own in a mirror (`src/rendering/hwrenderer/scene/hw_weapon.cpp:2415-2481`).
Flat sprite guns stay on their owner's screen only, so a friend with stock Doom guns looks empty-handed.

**Your own gun** is placed in this order (`RenderHUDModel`, `src/r_data/models.cpp:3411-3951`): the aim pose from the
controller (with weight and support already in it), then any wall shift of the hand, then the recorded seat, then the
mod-hand size.

**The off-hand gun** is not drawn while the off hand steadies the main gun
(`src/rendering/hwrenderer/scene/hw_weapon.cpp:2153`, `hw_weapon.cpp:2298`).

**Follow-hand props** (`FollowHandMode`) stick any actor's model to a hand, drawn at display rate. Modes 1 to 4,
optional: another player's hand, aim through the other hand, freeze (`src/r_data/models.cpp:2253-2425`). It is new in
REMA: DoomXR has no such field, so no older mod can expect it. RS_Avatar does not use it. RS_Ballistics hands out a gun kick
and says "the only consumer applies it to the prop's FollowHandOfs" (`rs_ballistics/zscript/rsb/recoil.zs:255-257`), so some
gun pack does. Modes 3 and 4 are the Selaco VR pack's, by the engine's comment (`src/r_data/models.cpp:2257-2259`).

**Hand anchors** go the other way: the body's hand is put on a model. Set `HandAnchorPropMain/Off` with the palm point
and two directions (`src/r_data/vr_rig.cpp:1075-1112`), and turn on `vr_gun_anchor_hand`, which is off and never saved
(`src/r_data/vr_avatar_pose.cpp:109`). Also new in REMA, and not used by RS_Avatar.

**Netplay:** LOCAL drawing, from SYNCED hands for other players.

## 10. Where a shot starts and where it goes

| Step | What | Cite |
|---|---|---|
| 1 | Hands go into your command each tic | see `05_NETPLAY.md` |
| 2 | Every machine latches them for the tic | `src/playsim/p_vrhand.cpp:73-121` |
| 3 | The pawn's `AttackPos`, `AttackAngle`, `AttackPitch` and off-hand twins are set from them, with the recorded seat and `VRGUNFIT` size | `src/playsim/p_user.cpp:131-302` |
| 4 | Every shot asks one function for its start | `P_ShotOrigin`, `src/playsim/p_map.cpp:317-345` |
| 5 | If the hand is through a wall, the shot starts in front of it | `sv_vr_shotclamp`, `src/playsim/p_map.cpp:314` |

`vr_handaim` is not a setting to change: the engine sets it for you when you play in VR (`src/g_game.cpp:1466-1474`),
and it tells the other machines you aim by hand (`src/d_netinfo.cpp:79`). `vr_override_weap_pos` is a test pose for the
desk; it is never saved (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1174`).

**Dual wielding.** The off hand has its own weapon slot, layers, trigger and aim. While a weapon's code runs, the engine
notes which hand is acting, so an old action function fires from the right hand without knowing about hands
(`src/playsim/p_pspr.cpp:783`, `src/playsim/d_player.h:460-662`).

**In single player** step 3 uses the live controller, not the tic's copy. In a netgame it uses the command. So aim feels
the same and is one tic fresher in single player.

**Netplay:** SYNCED. The laser dot's target is traced in the game itself (`src/playsim/p_user.cpp:104-129`).

## 11. Another player's hands

| Part | Where it comes from | Cite |
|---|---|---|
| Hand place | His synced aim, times *your* controller's measured aim-to-grip offset, times the default hand fit | `src/r_data/vr_rig.cpp:887-912` |
| Fingers | His grip, trigger, thumb touch, and `grip_<class>` or `gun_grip` | `src/r_data/vr_avatar_pose.cpp:460-557` |
| Gun | His synced hand frame | `src/r_data/models.cpp:3537-3551` |
| Left or right | **Your** `vr_control_scheme` | `src/r_data/vr_avatar_pose.cpp:472`, `vr_avatar_pose.cpp:2130`; `src/r_data/vr_rig.cpp:907` |

He does not get: worn fingers, Quake VR, support pose, wall stop, mod-hand sizing, finger tracking.

The comment beside this code says "handedness is not sent" (`src/r_data/vr_rig.cpp:824-825`). That is out of date: `vr_main_left` is sent as player info (`src/d_netinfo.cpp:90`), is kept
equal to the control scheme (`src/r_data/vr_rig.cpp:458-468`), and the holsters already read it per player
(`src/playsim/p_vrgear.cpp:377`).

What it does to a left-handed friend: his main hand's place is right and his gun is right, but your machine calls that hand
the *right* one. So the body reaches over with its right arm to where his left hand is, and the other way round.

## 12. Smaller parts

- **Live hand drives** (`src/r_data/model_handdrive.cpp`, 669 lines + 178). `SetModelSurfaceDrive` and its hinge and
  joint versions move one surface of a model with your hand at display rate, so a slide does not trail. Drawing only;
  game rules must decide "racked" from the synced hand. It also tells the support pin how far a pump may slide
  (`vk_openxrdevice.cpp:5601-5602`). New in REMA; RS_Avatar does not use it.
- **`vr_handpose.*`** (700 + 85 + 993 lines). Finger joints for one hand model, for actors of class `RS_VRHandRight` and
  `RS_VRHandLeft` only (`src/r_data/vr_handpose.cpp:462-476`, `vr_handpose.cpp:641`). Those classes are not in the engine's scripts or
  in RS_Avatar. Its header names test tools and source files that are not in this repo either. **It has a second job:** any
  model with follow-hand mode 3 or 4 is placed by its hand frame (`src/r_data/models.cpp:2148-2169`).
- **`RSHeld`** (`wadsrc/static/zscript/rs_held.zs`, 53 lines) holds a prop in a hand for script. Not used by the
  engine's scripts or RS_Avatar.

---

## 13. Settings

"Saved" means kept in the ini. "Shared" means it goes to other players. Nothing on this page is host-controlled except
`sv_vr_shotclamp`. "Menu" means either VR menu; a dash means console or ini only.

### Fingers and hands

| Setting | Default | Saved | Shared | Read at | Menu |
|---|---|---|---|---|---|
| `vr_qvrhands` | on | yes | no | `src/r_data/vr_qvrhands.cpp:44` | - |
| `vr_qvrhands_overlap` | 0.3 cm | yes | no | `vr_qvrhands.cpp:45`; not noticed until the gun moves in the hand (`vr_qvrhands.cpp:786`) | - |
| `vr_qvrhands_palm` | 3 cm | yes | no | `vr_qvrhands.cpp:50` | - |
| `vr_qvrhands_blend` | 0.12 s | yes | no | `vr_qvrhands.cpp:51` | - |
| `vr_grasp` | on | yes | no | `src/r_data/vr_grasp.cpp:30`. **Off turns off Quake VR too** (`vr_grasp.cpp:185`) | - |
| `vr_grasp_sink` | 0.15 cm | yes | no | `vr_grasp.cpp:31`, older solver only | - |
| `vr_avatar_mod_hands` | on | yes | no | `src/r_data/vr_rig.cpp:1007` | - |
| `vr_avatar_mod_hands_size` | on | yes | no | `src/r_data/models.cpp:3074` | - |
| `vr_avatar_mod_hands_scale` | 0.72 | yes | no | `models.cpp:3079`, only without a `VRGUNFIT` lump | - |
| `vr_avatar_wear` | on | yes | no | `models.cpp:3261` | - |
| `vr_hand_wall` | on | yes | no | `src/r_data/vr_avatar_pose.cpp:237` | - |
| `vr_gun_full_reach` | on | yes | no | `vr_avatar_pose.cpp:239` | - |
| `vr_thumb_rest`, `_stick`, `_low`, `_high` | 0.15, 0.30, 0.20, 0.10 | yes | no | `vr_avatar_pose.cpp:428-431` | - |
| `vr_hand_tracking` | on | yes | no | `src/common/rendering/vulkan/stereo3d/vk_openxr_handtracking.cpp:19` | - |
| `vr_hand_tracking_roll` | 0 | yes | no | `src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:1916` | - |

### Guns

| Setting | Default | Saved | Shared | Read at | Menu |
|---|---|---|---|---|---|
| `vr_weapons_world` | on | yes | no | `src/r_data/models.cpp:2954` | - |
| `vr_gun_size` | 1.0 | yes | no | `models.cpp:2964` | - |
| `vr_gun_anchor` | off | yes | no | `models.cpp:345` | - |
| `vr_gun_anchor_hand` | off | **no** | no | `src/r_data/vr_avatar_pose.cpp:109` | - |
| `vr_gun_anchor_qx`, `_qy`, `_qz`, `_qw` | 0, 0, 0, 1 | yes | no | `vr_avatar_pose.cpp:1338-1341` | - |
| `vr_gun_anchor_rake` | on | yes | no | `src/r_data/vr_rig.cpp:971` | - |
| `vr_rig_hold_weapons` | off | yes | no | `vr_rig.cpp:1439` | - |
| `vr_followhand_sim` | on | yes | no | `src/r_data/models.cpp:475` | - |
| `vr_posebench_fix`, `_fix_speed` | on, 0.5 | yes | no | `src/r_data/vr_posebench.cpp:41-42` | - |
| `vr_shot_haptics` | on | yes | no | `src/playsim/p_map.cpp:6737`; see §15, item 8 | - |
| `sv_vr_shotclamp` | on | no | **host decides** | `p_map.cpp:314` | - |
| `vr_handaim` | set by the engine | no | sent to all | `src/d_netinfo.cpp:79` | - |

### Two hands and weight

| Setting | Default | Saved | Shared | Read at | Menu |
|---|---|---|---|---|---|
| `vr_support_mode` | 3, hold grip | yes | no | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1024` | both |
| `vr_support_cone_enter`, `_exit` | 0.955, 0.900 | yes | no | `hw_vrmodes.cpp:1005-1006` | - |
| `vr_support_dist_min`, `_max` | 0.15, 0.90 m | yes | no | `hw_vrmodes.cpp:1010-1011` | - |
| `vr_support_slide_deadband` | 0.02 m | yes | no | `hw_vrmodes.cpp:1030` | classic |
| `vr_virtual_stock` | on | yes | no | `src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:888` | REMA |
| `vr_virtual_stock_thresh`, `_side`, `_down` | 0.381, 0.15, 0.10 m | yes | no | `vk_openxrdevice.cpp:889-895` | - |
| `vr_2h_virtual_stock_factor` | 0.5 | yes | no | `vk_openxrdevice.cpp:890` | - |
| `vr_2h_grip_sound` | 0.6 | yes | no | `vk_openxrdevice.cpp:897` | - |
| `vr_two_handed_weapons` | off | yes | no | **Nothing in this build** (§6) | REMA |
| `vr_stabilize_distance_inches`, `_requires_grab` | 8, off | yes | no | **Read, then ignored** (§6) | - |
| `vr_weight` | on | yes | no | `src/r_data/vr_weight.cpp:19` | REMA |
| `vr_weight_spring_*` (8) | see file | yes | no | `vr_weight.cpp:20-27` | - |
| `vr_heavy` | on | yes | no | `vr_weight.cpp:32` | - |
| `vr_heavy_*` (11) | see file | yes | no | `vr_weight.cpp:33-44` | - |

Because weight, the support hold and the stock change your hand *before* it is sent, two players may have them set
differently and stay in step.

**Desk and debug only, never saved:** `vr_qvrhands_diag`, `vr_grasp_diag`, `vr_gun_anchor_diag`, `vr_gunfit_debug`,
`vr_gunseat_debug`, `vr_avatar_mod_hands_ghost`, `rs_twohand_debug`, `vr_shotclamp_debug`, `vr_override_weap_pos`,
`vr_rig_fake*`.

---

## 14. Lumps and script functions

### Lumps

| Lump | One line | Read at |
|---|---|---|
| `VRHANDPOSE` | `rot grip_MyGun R thumb 1 -0.272703 0.436703 0.304604 0.801336` | `src/r_data/vr_avatar.cpp:127-136` |
| `VRHANDS` | `hand "fbx_b1_R.md3" 0 R` then 15 numbers | `src/r_data/models.cpp:3000-3019` |
| `VRWEAR` | `wear "fbx_b1_R.md3" 0 R` then 180 numbers | `src/r_data/models.cpp:3021-3040` |
| `VRWEARFIT` | `fit "c_doom_marine" R thumb 2` then 12 numbers | `src/r_data/vr_avatar.cpp:411` |
| `VRHANDFIT` | `fingers "doomslayer_default" 1.25` | `src/r_data/vr_avatar.cpp:376` |
| `VRBODYSOCKET` | `socket doomslayer_lowpoly R 1.0 2.0 3.0` | `src/r_data/vr_avatar.cpp:1078-1099` |
| `VRGUNFIT` | `size 0.90` and `gun "BFG10k" 3.00 4.71 -6.10` | `src/playsim/p_vrgunfit.cpp` |
| `VRGUNSEAT` | `seat Pistol R` then 16 numbers. **Do not ship one yet:** §15, item 2 | `src/playsim/p_vrgunseat.cpp:284-303` |
| `VRWEIGHT` | `RSMD_Glock 0.9 0 19` (class, kg, balance point in cm or 0, length in cm) | `src/r_data/vr_weight.cpp:411-443` |

All are read once per run and kept (§15, item 10). A bad line is reported in the console.

### Script

| Call | What it gives | Netplay |
|---|---|---|
| `players[i].GetVRHand(hand)` | ok, position, yaw, pitch, roll. The hand every machine agrees on | SYNCED |
| `players[i].GetVRHandInput(hand)` | grip, trigger, bits, stick, for that tic | SYNCED |
| `VRGunFit.Sized / Size / Socket` | The gun-size numbers, for a mod that places its own muzzle | SYNCED |
| `pawn.GripClaimMain/Off` | Say what a hand is holding: shapes the fingers, stops the support hold | Write it anywhere; read by drawing only |
| `pawn.GripHeldMain/Off`, `GripContext*`, `GripSubject*`, `TwoHandedHold` | What **this machine's** controller is doing | **LOCAL. Never use in game rules** |
| `actor.FollowHandMode`, `FollowHandPlayer`, `FollowHandOfs` | Stick a model to a hand | LOCAL drawing |
| `pawn.HandAnchorPropMain/Off` and its three vectors | Put the body's hand on a model | LOCAL drawing |
| `actor.SetModelSurfaceDrive...`, `SetModelJointDrive...` | A part that moves with the live hand | LOCAL drawing |
| `RSTwoHand.Hold / Kick / Held` | A two-hand hold driven by script | Hold and Held SYNCED if called from play code |
| `RSTwoHand.OffHand / Steer / KickNow` | What the last frame saw | **LOCAL** |
| `VRAvatarTable.Bench*` | Drives the pose bench | Solo only |

```
// In play code, the same on every machine:
int v; Vector3 pos; double yaw, pitch, roll;
[v, pos, yaw, pitch, roll] = players[pn].GetVRHand(1);
if (v) { /* the off hand is at pos */ }

// Tell the engine the off hand has a magazine, so the fingers and the support hold know:
players[pn].mo.GripClaimOff = GRIPSUBJ_Magazine;
```

---

## 15. What looks wrong

Most serious first. All from reading; none was reproduced.

**1. A heavy gun can come away from the drawn hand.** Weight is on by default and moves the hand's *aim*
(`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:5484-5536`). The body's hand is drawn from the *raw grip*
(`vk_openxrdevice.cpp:8667-8679`, `vk_openxrdevice.cpp:4710-4712`). The support pin has the same split: it rewrites the off hand's aim, not its grip
(`vk_openxrdevice.cpp:5538-5634`). Two comments say the opposite: "the drawn hand stays on it" (`src/r_data/vr_weight.h:9-10`) and "what the
hand and gun are drawn at" (`vk_openxrdevice.cpp:5487-5488`).
*What you would see:* swing a big gun and it lags out of your fist; steady a rifle and your off hand slides
about on the forend instead of staying where it took hold. Guns with `VRHANDS` rows (RSQ) are safe in the main hand, because that hand is placed
from the gun. Any other mod whose guns are models is exposed. Section 7 has the size of the gap on paper: small for a
pistol, over 10 cm for a BFG type.
*To settle it:* one headset test, a BFG-weight gun with no hand rows, swung hard and stopped.

**2. A shipped seat file would lose every gun after the first.** The bench writes `seat`, `qvrpose`, `fullpose` for each
gun (`src/r_data/vr_posebench.cpp:616-627`, `vr_posebench.cpp:324`). The drawing side reads all three (`vr_posebench.cpp:155-171`). The game side stops
at the first word it does not know, and it does not know `qvrpose` (`src/playsim/p_vrgunseat.cpp:295-296`). So for every
later gun the drawing would move and the shot would not. Nobody ships a `VRGUNSEAT` lump yet, so nobody has hit it. Your
own recorded seats are read from the ini and are fine.

**3. Steadying a gun also presses "previous weapon".** The off grip is sent to the button system as the left shoulder key
(`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:1626`, `vk_openxrdevice.cpp:5872-5877`). The VR defaults bind that key to
`weapprev` (`wadsrc/static/engine/vr/commonbinds.txt:24`), and the default layout does not change it
(`src/common/console/c_bind.cpp:844-846`, `wadsrc/static/engine/vr/defbind1.txt`). The support hold is taken by the same
grip (`vk_openxrdevice.cpp:5302`) and nothing holds the key back. Only a grip that starts inside a holster is held back
(`vk_openxrdevice.cpp:5873`), and the note on that setting names this very key (`vk_openxrdevice.cpp:224`).
RS_Avatar does not rebind it either. If the main grip is also held, the same squeeze sends another key, D-pad up
(`vk_openxrdevice.cpp:1626`, `:5874-5875`), which the VR defaults bind to the automap
(`wadsrc/static/engine/vr/commonbinds.txt:29`).
*What you would see on a fresh install:* put your other hand on the barrel, squeeze, and the gun changes. With both grips
held, the map opens. If your ini has other bindings for those buttons you will never have seen it.

**4. RS_Avatar's 113 fitted finger poses load and are never picked.** The file itself is found: a lump's ending is ignored
(`src/common/filesystem/source/filesystem.cpp:160-163`). The engine names the pose after the hand model, `rsq_<file>_<frame>`
(`src/r_data/models.cpp:3183-3185`), then looks for it with `grip_` in front (`src/r_data/vr_avatar_pose.cpp:695`). The
lump says `rsq_fbx_...` with no `grip_` (`rs_avatar/VRHANDPOSE.rsq`), and the tool that wrote it says the engine asks for the
bare name (`tools/avatar/gen_modhand_poses.py:10`). So it falls back to `gun_grip`.
*Who sees it:* only hands that do not use worn fingers: `pechenko_doomslayer`, left-handed play, or `vr_avatar_wear 0`.

**5. The two-handed menu switch does nothing.** TWO-HANDED WEAPONS in the REMA menu
(`wadsrc/static/zscript/ui/menu/remamenus.zs:414`) sets a value only the old OpenVR path reads (§6).

**6. Steadying works without a gun.** The support hold checks the grip, the distance and the angle, but not what is in
the main hand (`vk_openxrdevice.cpp:5223-5305`). Fists or a sword count. *What you would see:* throw a guard up with your
fists, grip held, one hand ahead of the other, and the punching hand's aim swings toward the off hand.

**7. In co-op your controller buzzes for your friend's shots.** The buzz in all three shot paths asks only "did a player
fire" (`src/playsim/p_map.cpp:6791-6803`, `p_map.cpp:7979-7994`; `src/playsim/p_mobj.cpp:9155-9174`), while the kick on the line
between them does check that it is you (`p_map.cpp:6796`). The buzz came from DoomXR that way. Feel only; the game stays
in step.

**8. Turning off shot haptics also turns off heavy recoil.** The kick call sits inside the haptics test
(`src/playsim/p_map.cpp:6791-6796`, `p_map.cpp:7979-7984`; `src/playsim/p_mobj.cpp:9155-9164`). A mod that takes over haptics
through `RSHapticsService` does the same to you.

**9. RS_Avatar loaded, body set to none, RSQ guns: no hands at all.** The takeover hides the mod's hand whenever you are
in VR with `vr_avatar_ownbody` on, without checking that a body is worn (`src/r_data/models.cpp:3917`, `models.cpp:3323-3340`).
Nothing replaces it. A friend who wears no body looks the same to you.

**10. Hand tables survive an in-process restart.** Switching launcher profile restarts the engine inside the same process
(`src/menu/profiledef.cpp:28-42`). The hand, seat, socket and weight tables are guarded by "already read" flags that
nothing resets (`src/r_data/models.cpp:2982`, `src/r_data/vr_weight.cpp:409`, `src/r_data/vr_avatar.cpp:1077`). The next
mod set would use the last one's hands and weights. A netgame relaunch is a fresh process, so it is safe. Holster and
grab tables have the same fault and *are* game state: see report 04 and 06.

**11. A left-handed friend is drawn with his arms crossed.** §11. His gun is where it should be and his shots are right. The
body reaches each hand with the wrong arm, so a right hand sits where his left hand is.

**12. A flat player sees two hands on RSQ guns in a mirror or on a friend.** The takeover needs VR on the machine doing
the looking (`src/r_data/models.cpp:3917`), and remote guns are not resized (`models.cpp:3544-3545`).

**13. Small ones.**
- A bench-recorded grip for the off hand's own gun is ignored in Quake VR form (`src/r_data/vr_qvrhands.cpp:757`).
- A gun whose model a script swaps at run time is solved on its original mesh, because the solver is given the model
  list from MODELDEF (`src/r_data/models.cpp:3919-3926`).
- Finger-tracking data is not cleared when a hand's frame starts (`src/r_data/vr_rig.cpp:722-731`), so a flag from a
  tracked frame can last into one where nothing refreshes it.
- `vr_posebench` from the console has no netgame check (`src/r_data/vr_posebench.cpp:555` against `vr_posebench.cpp:680`).
- In single player, steadying a gun stops the off-hand gun from firing; in a netgame it does not
  (`src/playsim/p_pspr.cpp:773-776`, `p_pspr.cpp:1135`).

**Sync suspicions passed to report 06:** the pawn's `Grip*`, `TriggerValue*`, `ThumbPos*`, `FingerTouch*` fields and
`TwoHandedHold` are written on one machine only (`vk_openxrdevice.cpp:5144-5196`, `vk_openxrdevice.cpp:5342`) and nothing marks them so that
play code cannot read them. The script comments warn about it (`wadsrc/static/zscript/actors/actor.zs:1172-1199`).
Writing a grip claim is safe; reading one back in game rules is not. `P_ClearVRHands` says it runs on disconnect and level change
(`src/playsim/p_vrhand.h:98-100`) and has no caller (`src/playsim/p_vrhand.cpp:186`).

---

## 16. Doubles and leftovers

| Pair | Which one runs |
|---|---|
| Quake VR DLL and the older solver | The DLL. The older one only when it cannot |
| Worn fingers and both solvers | Worn fingers, where the body and hand frame have rows |
| Named `grip_<type>` poses and the solvers | Both: the pose is the base, the solver replaces the fingers that touch |
| Support hold and `RSTwoHand` | `RSTwoHand` while a script drives it, then half a second later the engine's again |
| Recorded seat, `VRGUNFIT`, `vr_fit_wpn_*`, `vr_gun_anchor` | Seat and `VRGUNFIT` together. The last two are off |
| `vr_avatar_pose.cpp` fingers and `vr_handpose.cpp` fingers | Never both: one is for worn bodies, one for an actor nobody makes any more |
| `VRWEIGHT` and `MASSDEF` | Both, for different things |

### CUT? candidates

"Protected" below means RS_Avatar, netplay, or an ordinary Doom mod. "Not in DoomXR" matters because a mod written before
REMA cannot be using it.

| What | Lines | Evidence | Note |
|---|---|---|---|
| Live hand drives (`src/r_data/model_handdrive.*`, 847) **and** the joint drive (`src/r_data/model_jointdrive.*`, 1,575) | 2,422 | (a) nothing in the engine's scripts, its tools, RS_Avatar, RS_Radiance or RS_Ballistics calls a `SetModel...Drive` or a joint setter; (b) not in DoomXR | **Both or neither.** See "What each cut drags with it" |
| Older finger solver, `src/r_data/vr_grasp.cpp:206-400` | ~195 | (a) returns before it when the DLL loads and can do that gun (`vr_grasp.cpp:204`); (b) the build copies the DLL whenever the file is in the repo, and it is (`src/CMakeLists.txt:1732-1741`) | The safety net. It also still runs with the DLL loaded, for a gun or a hand the DLL refuses (`src/r_data/vr_qvrhands.cpp:744-775`). Keep it until the fixed Windows DLL has run in your headset |
| Hand anchors `HandAnchorProp*`, `vr_gun_anchor_hand`, `src/r_data/vr_rig.cpp:1075-1112` | ~50 | (a) never set by the engine's scripts or RS_Avatar; (b) not in DoomXR | The mod-hand takeover shares the function around it; that part stays. Also `src/r_data/vr_avatar_pose.cpp:2809` and `src/playsim/p_mobj.cpp:208-209` |
| `vr_two_handed_weapons` row, `vr_stabilize_*`, `StabilizeReach`, the proximity code | ~60 | (a) result fixed to false (`vk_openxrdevice.cpp:4889`); (b) the only other reader is the old OpenVR path, itself a CUT? in `01` | At least remove the menu row. Keep the `StabilizeDistance` weapon property so mods that set it still load |
| `vr_rig_hold_weapons` placement, `src/r_data/vr_rig.cpp:2631-2660` | ~30 | (a) off by default (`vr_rig.cpp:1439`); (b) RS_Avatar never sets it | RS_Avatar's fit mode still edits the strings it reads |
| `vr_gun_anchor` path, `src/r_data/models.cpp:2340-2395` | ~55 | (a) off by default (`models.cpp:345`); (b) RS_Avatar never sets it | Same strings as above |

### MOVE OUT

Both work. Both were made for one game, by the engine's own comments.

| What | Lines | Why | Note |
|---|---|---|---|
| `src/r_data/vr_handpose.cpp`, `.h`, `vr_handpose_math.h` | 1,778 | Its fingers run only for two actor classes that are in neither the engine's scripts nor RS_Avatar (`vr_handpose.cpp:462-476`, `vr_handpose.cpp:641`). Its hand frame serves follow-hand modes 3 and 4, which "the Selaco VR pack sets" (`src/r_data/models.cpp:2257-2259`) | Its hooks go too (`models.cpp:2137-2173`, `models.cpp:4578`, `models.cpp:4621`), and with them modes 3 and 4 as grip poses |
| `RSTwoHand`: `src/playsim/rs_twohand.cpp`, `.h`, `rs_twohand.zs` | 455 | "The interface is here so the Selaco VR pack loads" (`wadsrc/static/zscript/rs_twohand.zs:3-4`) | Eight checks go with it: `src/r_data/vr_rig.cpp:858`; `vk_openxrdevice.cpp:5256`, `:5639`, `:8676`; `src/playsim/p_map.cpp:6801`, `:7990`; `src/playsim/p_pspr.cpp:773`; `src/playsim/p_mobj.cpp:9169` |

### Taken off the list

**Follow-hand props** (the `FollowHand*` fields and `src/r_data/models.cpp:2253-2425`, about 170 lines) are **UNKNOWN**, not a
CUT?. RS_Ballistics' own comment says a gun pack uses them (§9). The cited block also places guns with the MODELDEF "follow
hand" flags, so it could not go whole. Other readers: `src/playsim/a_dynlight.cpp:1132-1140`,
`src/rendering/hwrenderer/scene/rs_held.cpp`, `src/r_data/vr_rig.cpp:1088`, and savegames (`src/playsim/p_mobj.cpp:485-495`).

### What each cut drags with it

| Cut | Also change, in the same step |
|---|---|
| Hand drives and joint drive | The joint drive is built on the hand drive (`src/r_data/model_jointdrive.cpp:64`, `:479`), so cutting only the hand drive breaks the build. Then `src/playsim/actor.h:44`, `:1399-1407`; `src/r_data/models.cpp:45`, `:1468-1477`, `:4728-4754`; the script functions from `src/playsim/p_actionfunctions.cpp:8052` and their lines in `wadsrc/static/zscript/actors/actor.zs:2693-2745`; `src/CMakeLists.txt:1170-1171`; and the support pin's question about a pump (`vk_openxrdevice.cpp:44`, `:5601-5602`), whose answer becomes "it does not slide" |
| `vr_stabilize_*` | Two lines in the engine's own pack, or the game does not start. See the same list in `01` |
| `RSTwoHand` | `src/CMakeLists.txt:986` and `wadsrc/static/zscript.txt:360` |

**One gap in this evidence.** Your VR gun packs (RSQ, the BD22 VR pack) are not among the repos on this machine. If they
use follow-hand props or either drive, those rows change.

**Not a cut:** `libraries/quakevr_hands/upstream` is large (701 files) but it is source for the DLL, not compiled into
the engine.

---

## 17. Not settled

| Question | What would settle it |
|---|---|
| How far does a heavy gun really leave the drawn hand? | Headset, `vr_weight 1` against `0`, with a non-RSQ gun |
| What does the Quake VR solve cost at 90 Hz while firing? | Frame time with `vr_qvrhands 0` against `1`, on Windows |
| Does the fixed Windows DLL load and stay up? | One run; the console prints `Quake VR hands: qvrhands.dll (...)` |
| Is a role-2 prop noted before the body's hand is posed in the same frame? | A print of both in one frame, or the headset: an open hand on the prop means no |
| Do worn fingers look right on all four fitted bodies? | Headset. The rows exist; only you can judge them |
| Does hand tracking work, and is the palm the right way round? | One headset run. The code itself says "NOT CHECKED ON A HEADSET" (`vk_openxrdevice.cpp:4681`) |
