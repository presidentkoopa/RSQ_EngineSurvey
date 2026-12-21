# 02. The body: what is drawn under your headset, and what the game itself knows about it

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 and iAmErmac's DoomXR (28e693e).
**Question answered:** REMA has several pieces of code that each work out a body. Which one is real when you play, which
one is asleep, and which one is replaced by a later one?

**Checked:** the source was read end to end for this area, and every line cited here was opened. A second reader went over
it afterwards (`checks/02_check.md`). **Not checked:** nothing was compiled or run. No headset, no test rig. Where this
report says "by reading", a run could still prove it wrong.

Hands, fingers and grips are in `03`, holsters and grabbing in `04`, netplay in `05` and `06`, the RS_Avatar boundary in
`07`. This report points at them and does not repeat them.

---

## In plain words

1. When you look down in the headset you see a body. This report asks which parts of it follow you and which do not.
2. **Working:** your hands, your arms, and which way your chest faces.
3. **Not working on a fresh install:** your back, hips, knees and feet. You duck, the body stays stiff, and your eyes sink
   down into its chest.
4. The code that bends them is finished and switched on. It waits for a second switch that is off and in no menu. **On your
   own PC that switch is probably already on**, left on by old test start-up files. A friend's PC would not have it.
5. Without it, the menu entry "Show your body: full body" changes nothing you can see.
6. **Playing with a friend, his body looks to be drawn in the wrong place:** inside you, facing your way, arms reaching for
   where his hands really are, and his helmet comes along. That comes from reading. One picture from a two-player test would
   prove or clear it.
7. **The mirror looks to show you with no head and no helmet.** Also from reading. One picture would settle it.
8. Leg and hip trackers need three switches. The menu flips one, so they connect and the body ignores them.
9. The game keeps five separate notes of how tall you are, and they can disagree.
10. A second, invisible body carries your holsters. It is the same on every player's PC. It is sound, and it must stay.
11. Very little here is junk. The mess is half-connected switches, not dead code.

---

## What drives what, with default settings

This is the main answer. "Default" means a fresh ini plus RS_Avatar as it ships.

| Part of you | What drives it by default | What would drive it if switched on | Evidence |
|---|---|---|---|
| Where the drawn body stands | Your eye position minus the body's own eye offset, feet on the pawn's floor | Same | `src/r_data/vr_rig.cpp:2480-2485` |
| How big it is | Tallest eye height held for one second this level, or `vr_fit_height` if you set it | Neck pivot fit if `vr_fit_neck` is set | `src/r_data/vr_rig.cpp:2323-2382`, `:2403-2420` |
| Which way it faces | The game's own torso, with your stick turn added early | A tracker's measured hips | `src/r_data/vr_rig.cpp:1614-1662`, `:1691-1723` |
| Hips, spine, chest | **Nothing. Rest pose** | `vr_body` solver, fed by `vr_bodyinfer` | `src/r_data/vr_body.cpp:842-852`, `src/r_data/vr_bodyinfer_input.cpp:723`, `:747` |
| Legs and feet | **Nothing. Rest pose** | Same solver, legs part | `src/r_data/vr_avatar_pose.cpp:1908-1909` |
| Head and neck | Head tilt only; hidden from your own eyes | The solver's chain | `src/r_data/vr_avatar_pose.cpp:3260-3270` |
| Hands | The controller's grip pose | Same | `src/r_data/vr_avatar_pose.cpp:2102-2110` |
| Elbows, shoulders | The FRIK arm solver, then a push out of the torso | RS solver (`vr_arm_solver 1`) | `src/r_data/vr_avatar_pose.cpp:2978`, `:2982`, `src/r_data/vr_armsolver.cpp:40` |
| Fingers | Trigger, grip and touch values | See `03` | see `03` |
| Holsters on you | The game's own torso, not the drawn body | Same | `src/playsim/p_vrgear.cpp:380` |
| Sitting down | The torso notices. The drawn legs do not | `vr_bodyinfer`, then the seated source | `src/playsim/p_vrtorso.cpp:255-259`, `src/r_data/vr_body.cpp:3455-3511` |

**Why the solver is asleep.** `vr_body` is 2 and saved (`src/r_data/vr_body.cpp:107`). Each frame the solver asks a list
of sources for a head and a pelvis. It gives up if either is missing (`src/r_data/vr_body.cpp:842-852`). There are four
sources:

| Source | Priority | Gives a head? | On by default? | Evidence |
|---|---|---|---|---|
| `slimevr` | 20 | No. Pelvis, chest, thighs, shins, feet only | No, three switches | `src/r_data/vr_bodyinfer_input.cpp:1283-1290`, `:1303`, `:1225` |
| `seated` | 15 | No. Pelvis and feet only | Yes, but useless alone | `src/r_data/vr_body.cpp:525`, `:3455` |
| `inferred` | 10 | **Yes, the only real one** | **No** | `src/r_data/vr_bodyinfer_input.cpp:1301`, `:723`, `:747` |
| `desk` | 0 | Yes, made-up numbers for desk tests | No, debug | `src/r_data/vr_body.cpp:516`, `:117` |

With `vr_bodyinfer` off no source has a head. So `vr_body 2` runs, asks, is refused, and the spine and legs keep the
model's rest pose.

The comment above `vr_body` tells the same story about an earlier version of this trap. It says the switch was made on by
default and saved on 2026-10-16 because every launch without it "started with sitting, standing, leaning, ducking, lying
down and walking all switched off" (`src/r_data/vr_body.cpp:102-106`). The second switch was not changed with it.

---

## The table

| Feature | What it does | Who uses it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1. The rig (`FVRRig`) | Turns controller poses into hand targets once per headset frame | RS_Avatar, held guns | Yes | LOCAL | Small, once per frame | - | **CORE** |
| 2. Body placement and size | Stands the drawn body under your eyes, sizes it | RS_Avatar | Yes, when an avatar is worn | LOCAL | Small, per draw | 9 (its own height) | **CORE** |
| 3. Heading | Which way the drawn body faces | All worn bodies | Yes | LOCAL, fed by SYNCED | Small, once per frame | Three older writers inside the same function | **CORE** |
| 4. Avatar poser | Fingers, hands, arms, hiding, palette | RS_Avatar | Yes | LOCAL | Per draw, so per eye and per mirror | - | **CORE** |
| 5. FRIK arm solver | Shoulder, elbow, wrist | Every worn body | Yes | LOCAL | Per arm per draw | 6 | **CORE** |
| 6. RS arm solver | A second arm solver | A test checklist only | No | LOCAL | Same as 5 | 5 | **UNKNOWN** |
| 7. Whole-body solver (`vr_body`) | Spine, hips, legs, stepping, air tuck | RS_Avatar's bodies, once 8 is on | Switch on, **idle** | LOCAL | Once per frame, local body only | - | **CORE** if the body is meant to bend |
| 8. Body inference (`vr_bodyinfer`) | Guesses hips, chest, lean from head and hands | Feeds 7 | **No** | LOCAL | Once per frame | 3, 9 | **CORE** with 7 |
| 9. The torso in the game (`p_vrtorso`) | Facing, seated or standing, anchor for holsters | Holsters, RS_Avatar scripts, 3 | Yes, always | **SYNCED** | Small, every player every tic | 8 works out the same things for drawing | **CORE** |
| 10. Seated pose | Puts the drawn legs in a chair | RS_Avatar's bodies, once 8 is on | On, but needs 8 | LOCAL | Small | 9 decides seated | **KEEP**. Its chair hook for game packs: **MOVE OUT** |
| 11. Neck pivot fit | Measures the point your head turns about | RS_Avatar's bodies, after a console command | No, nothing fitted | LOCAL | None until run | - | **KEEP** |
| 12. Pawn stands under feet (`vr_body_anchor`) | A lean moves the view, not the pawn | Nobody found | No | LOCAL, single player only | Small | Normal room-scale | **UNKNOWN** |
| 13. SlimeVR trackers | Real hips, chest and legs | Players with trackers, once all three switches are on | No | LOCAL, off in netgames | A reader thread | 8 | **UNKNOWN**. `README.md` sells it; nothing in RS_Avatar or netplay needs it |
| 14. Head and body hiding | What you see of yourself | Every worn body | Yes | LOCAL | Per draw | Three modes | **CORE** |
| 15. Worn things and the helmet | Fixes an actor to a bone | RS_Avatar's helmet and gear | Yes | LOCAL | Small | `04` holsters | **CORE** |
| 16. Mirrors | You, seen from outside | RS_Avatar's mirror | On request | LOCAL | One more full body draw | - | **KEEP** |
| 17. Other players' bodies | Friends' bodies in co-op | RS_Avatar | Yes, **wrong place by reading** | LOCAL, fed by COMMAND | Same as your own, per body | - | **CORE** |
| 18. Body record and replay | Records a session of head and hands | RS_Avatar's menu | No | LOCAL | Disk only while recording | `vr_replay_*`, `ghost_*`, VR demos | **KEEP** |
| 19. Adding a body (VRAVATAR) | The files that describe a body | RS_Avatar | Yes | LOCAL | At load | - | **CORE** |
| 20. Joint drive | Moves a gun's or prop's bones at draw time | No caller found | When a script asks | LOCAL | One compare if unused | The hand drives in `03` | **CUT?**, only together with those |
| 21. Self-test | Proves the maths | Developers | Console only | none | None | - | **KEEP** |

---

## The path, frame by frame and tic by tic

**Each headset frame, for drawing**

| Step | What happens | Where |
|---|---|---|
| 1 | The headset layer reads head and controller poses | see `01` |
| 2 | `FVRRig::Get` rebuilds hand targets once per headset frame and runs the inference step | `src/r_data/vr_rig.cpp:615-648` |
| 3 | The model drawer meets an actor with `VRRigRole` 1 | `src/r_data/models.cpp:4565-4566`, `:4618-4619` |
| 4 | It asks where the body stands, how big it is and which way it faces | `src/r_data/vr_rig.cpp:2234-2539` |
| 5 | `VRAvatar_Pose` unpacks the rest pose | `src/r_data/vr_avatar_pose.cpp:1644-1700` |
| 6 | The whole-body solver is asked for spine and legs. By default it refuses | `src/r_data/vr_avatar_pose.cpp:1896`, `:1908-1909` |
| 7 | Fingers curl, then each hand is put on its controller | `src/r_data/vr_avatar_pose.cpp:2030-2080`, `:2102-2110` |
| 8 | A hand that would pass a wall is stopped | `src/r_data/vr_avatar_pose.cpp:2455` |
| 9 | The arm solver finds shoulder and elbow; the elbow is pushed out of the torso | `src/r_data/vr_avatar_pose.cpp:2978`, `:2982` |
| 10 | Your own head is shrunk to nothing, then everything above the chest | `src/r_data/vr_avatar_pose.cpp:3225-3247`, `:3444-3504` |
| 11 | The pose goes back to the model drawer and is uploaded | `src/r_data/vr_avatar_pose.cpp:3680-3681` |
| 12 | Bone places are kept so a helmet or holster can ride them | `src/r_data/vr_rig.cpp:93-149` |

Steps 4 to 11 run for every draw of the body: once per eye, and again for each mirror. Only the spine and leg answer is
kept for the frame (`src/r_data/vr_body.cpp:819`).

**Each game tic, for the game itself**

| Step | What happens | Where |
|---|---|---|
| 1 | Every player's command brings his head height, pitch, turn and both hands | `src/playsim/p_user.cpp:2170-2171` |
| 2 | `VRTorso_Update` runs for that player, on every machine | `src/playsim/p_user.cpp:2174` |
| 3 | Holsters are placed on that torso | `src/playsim/p_user.cpp:2177` |

The drawn body reads step 2 (for heading). Step 2 never reads the drawn body.

---

## 1. The rig: from controllers to hand targets

- `FVRRig::Get` is the one place drawing code asks for hands. It recomputes when the headset frame number changes, and
  hands back the same answer for the rest of that frame (`src/r_data/vr_rig.cpp:615-647`). Without a headset it uses the
  screen's frame time instead (`src/r_data/vr_rig.cpp:634`).
- The same call starts the inference step (`src/r_data/vr_rig.cpp:645`). Nothing else on the draw path does.
- The headset layer runs its setup twice in a level frame, so the frame number goes up twice (`01`, section 3). The rig is
  then rebuilt when it is next asked, not twice per eye.
- An actor joins the rig by a number: `VRRigRole` 1 is a body, 2 is a held weapon
  (`wadsrc/static/zscript/actors/actor.zs:785-791`). It is not saved in a savegame, so scripts set it again every tic
  (`rs_avatar/zscript/avatar/handler.zs:127`).
- Role 2's own placement is switched off by `vr_rig_hold_weapons` (`src/r_data/vr_rig.cpp:2632`). Role 2 still does one
  useful thing first: it records which gun is in which hand (`src/r_data/vr_rig.cpp:2613-2629`). So the role is alive and
  only the placement under the switch is dead.

**Netplay:** LOCAL. Drawing only.

## 2. Where the body stands and how big it is

All of this is `BuildBodyFrameMatrix` (`src/r_data/vr_rig.cpp:2234-2539`).

| Question | Answer | Evidence |
|---|---|---|
| Whose body data? | The avatar whose actor class matches the actor being drawn | `src/r_data/vr_rig.cpp:2249` |
| Where, left to right | `r_viewpoint.Pos`, moved back by the body's own eye offset along its heading | `src/r_data/vr_rig.cpp:2480-2485` |
| Where, up and down | The floor under the pawn, smoothed for you, raw for others | `src/r_data/vr_rig.cpp:2265`, `:1739-1752` |
| How big | Your height divided by the model's own eye height | `src/r_data/vr_rig.cpp:2403-2420` |
| What counts as your height | `vr_fit_height` if between 0.8 and 2.4 m, else the tallest eye height held for one second on this level | `src/r_data/vr_rig.cpp:2326-2335`, `:2353-2381` |
| When it refuses | No data, no `vr_avatar` setting, or an eye 1 or less, or more than 400 units above the floor | `src/r_data/vr_rig.cpp:2245`, `:2250-2258`, `:2288-2295` |
| What you see when it refuses | No body at all, plus a red console line | `src/r_data/models.cpp:1865-1872` |

Three results of the "tallest" rule worth knowing:

- Ducking does not shrink the body, and its feet stay on the floor. With the spine asleep (section 7) nothing else gives, so
  your eyes go down into the chest of the stiff body.
- Every new level starts again from zero (`src/r_data/vr_rig.cpp:2360`). Sit down as a level loads and you get a small body
  until you stand up for a second.
- Playing seated all the time without `vr_fit_height` gives a body sized to your seated height.

**Limits.** No bone limit was found here: every array is sized to the model's joint count
(`src/r_data/vr_avatar_pose.cpp:1656-1660`). Any model format with joints, base frames and inverse base frames can be
posed; anything else is drawn unposed (`src/r_data/vr_avatar_pose.cpp:1657-1663`). IQM swaps two axes on load and Source
models do not; the code asks the model which it is (`src/r_data/vr_avatar_pose.cpp:1665`).

**Netplay:** LOCAL. But see section 17: it always uses *this* machine's eye.

## 3. Which way the body faces

`VRRig_BodyYaw` (`src/r_data/vr_rig.cpp:1523-1727`) holds four writers, one after another. **The last one to run wins.**

| Order | Writer | Runs when | Result by default |
|---|---|---|---|
| 1 | Head follow: the body turns when your head is more than 45 degrees off it | Always | Computed, then thrown away |
| 2 | Inference's hips | `vr_bodyinfer` on | Not run |
| 3 | **The torso in the game**, with the part of your stick turn the game has not seen yet added on | `vr_body_simtorso` on and the torso is valid | **This one is what you see** |
| 4 | A tracker's measured hips, blended by its confidence | A tracked source has a pelvis | Not run |

Evidence, in order: `src/r_data/vr_rig.cpp:1575-1593`, `:1602-1605`, `:1614-1662`, `:1691-1723`.

So `vr_body_yaw_deadzone`, `vr_body_yaw_follow` and `vr_body_yaw_maxneck` do nothing to the drawn body while writer 3 is
live. They still matter to inference, which borrows them (`src/r_data/vr_bodyinfer_input.cpp:99-101`), and to a desktop
player, who has no torso (section 9).

With inference on, writer 3 still beats writer 2 for the facing of the whole body. Inference then only adds the chest's
own twist.

The answer is kept once per screen frame, so both eyes agree (`src/r_data/vr_rig.cpp:1539-1546`).

**Netplay:** LOCAL. It reads a SYNCED value and never writes one.

## 4. The avatar poser

`VRAvatar_Pose` (`src/r_data/vr_avatar_pose.cpp:1644-3838`) is one function of about 2,200 lines. It runs for every draw
of every actor with role 1. In order:

1. Turn the model's stored bones into plain positions. Measure the skeleton once per model
   (`src/r_data/vr_avatar_pose.cpp:1677-1700`).
2. Work out how your arm compares with the model's arm (`src/r_data/vr_avatar_pose.cpp:1797-1877`).
3. Ask for spine and legs (`src/r_data/vr_avatar_pose.cpp:1890-1910`). See section 7.
4. Curl the fingers (`src/r_data/vr_avatar_pose.cpp:2030-2080`). See `03`.
5. Put each hand on its target (`src/r_data/vr_avatar_pose.cpp:2102-2110`, `:2132-2140`).
6. Hold the hand inside arm's reach, unless it holds a gun and `vr_gun_full_reach` is on
   (`src/r_data/vr_avatar_pose.cpp:2289-2299`).
7. Stop the hand at walls. It fires one line trace from shoulder to hand for your own hands only, and eases back over about
   a tenth of a second (`src/r_data/vr_avatar_pose.cpp:2455`, `:2510-2518`).
8. Solve the arms (section 5), hide what you should not see (section 14), and hand the bones back.

**Arm size while ducking.** The arm maths converts units using your eye height *right now*, while the body is sized from
your standing height. The code's own comment says the arms and the body "have been using two different metres"
(`src/r_data/vr_avatar_pose.cpp:1814-1825`). The fix exists, `vr_avatar_armk_ref`, and is off (`:141`). By reading, with
`vr_fit_armspan` set, ducking changes the arm length used by the solver (`:1845-1876`).

**Netplay:** LOCAL.

## 5. The arm solver in use: FRIK

- `vr_avatar_armik` is on and saved, so the arms are solved (`src/r_data/vr_avatar_pose.cpp:228`, `:2978`).
- `vr_arm_solver` 0 picks FRIK, a port of the arm solver from a Fallout 4 VR body mod (`src/r_data/vr_armsolver.cpp:40`).
  It lives in `src/r_data/vr_armik.cpp`, 943 lines, which also holds the leg solver used by section 7.
- After it, `vr_arm_clear_torso` swings an elbow out if it landed inside the body (`src/r_data/vr_avatar_pose.cpp:2982`,
  `src/r_data/vr_armsolver.cpp:370-398`). It needs the torso sizes from the body's data file.
- State for smoothing is kept for 16 bodies (`src/r_data/vr_avatar_pose.cpp:1630`). A 17th would steal the oldest slot each
  frame and lose its smoothing. `README.md:33` speaks of four players, so sixteen is plenty.

**Netplay:** LOCAL.

## 6. The second arm solver: RS

- `vr_arm_solver 1` runs an arm solver written for REMA. The file says it has no Fallout constants and needs no unit
  conversion (`src/r_data/vr_armsolver.cpp:27-29`).
- Nothing turns it on. No launcher in this repo, no menu and nothing in RS_Avatar names it. The only mention outside the engine is an optional line in
  a test list: "arm solver compare" (`tools/claude_bridge/desktop/REMA TEST CHECKLIST 1027.txt:30`) and a line in
  RS_Avatar's hand-off that lists it among a build's changes (`rs_avatar/HANDOFF_2026-10-28.md:28`).
- The self-test runs both solvers (`src/r_data/vr_rig_selftest.cpp`, the loop over `VRARMSOLVER_COUNT` in the command at
  line 1668), so it is kept honest at no cost.

It is not a CUT? yet. It would remove the odd arm-size problem in section 4 at the root, because it does not use that unit
conversion. What is missing is somebody trying both in a headset.

## 7. The whole-body solver (`vr_body`)

**What it does when it is fed.** `src/r_data/vr_body.cpp`, 3,650 lines.

| Part | How it works | Where |
|---|---|---|
| Spine | A chain from hips to head. The bend is shared out by bone length. The chain is then slid so the head lands on the headset | `src/r_data/vr_body.cpp:883-1023` |
| Shoulders and arms | Carried on the moved chest, so the arm solver starts from the right place | `ArmBase`, used at `src/r_data/vr_avatar_pose.cpp:2481` |
| Legs | Two-bone solve per leg. The knee is a hinge | `src/r_data/vr_body.cpp:1258`, `:1512-1524` |
| Knee and floor | A knee that would go under the floor is lifted | `src/r_data/vr_body.cpp:1603-1654` |
| Feet with no trackers | Stand still and take steps: walking, balance and running have their own rules | `src/r_data/vr_body.cpp:2374-3004` |
| Feet with trackers | A foot that is low and slow is pinned to the floor, so it does not skate | `src/r_data/vr_body.cpp:2395-2450` |
| In the air | Legs hang and tuck while the pawn is off the floor | `src/r_data/vr_body.cpp:1323-1356` |
| Fades | When a source appears or goes, each part blends over `vr_body_fade_s`, 0.2 s | `src/r_data/vr_body.cpp:432-502` |

Step length, swing time and lift are worked out from the leg length of the body you wear
(`src/r_data/vr_body.cpp:2105-2126`). A lump called `vrbody.txt` can replace them (`:2134-2218`). None ships in the
engine's `wadsrc` or in RS_Avatar.

**`vr_body` values.** 0 is off. 1 is spine, head and arms. 2 adds legs (`src/r_data/vr_body.cpp:98-100`).

**Gates, in order** (`src/r_data/vr_body.cpp:802-852`). It refuses when:

1. `vr_body` is 0, or the body frame is not valid;
2. **the body is not the local player's** (`:815-816`);
3. the skeleton has no measured chain;
4. no source answers, or the source has no head or no hips.

Gate 4 is where default settings stop. `vr_body_diag 1` prints the reason once a second
(`src/r_data/vr_avatar_pose.cpp:1916-1955`). The console command `vr_body_source` says whether any source answers.

**Cost.** One solve per screen frame, for one body only. The second eye and the mirrors reuse it
(`src/r_data/vr_body.cpp:819`). The floor under each foot is looked up in the level (`:1238-1250`). No timing was measured
for this report.

**Netplay:** LOCAL. Your friends never see your spine bend, your knees or your steps, even with every switch on, because of
gate 2.

## 8. Body inference (`vr_bodyinfer`)

- **What it is.** A guess at hips, chest and lean from the head and two hands. The maths is in
  `src/r_data/vr_bodyinfer.cpp` (546 lines) and has no engine calls in it, so the recorder can replay it at a desk. The
  engine side is `src/r_data/vr_bodyinfer_input.cpp` (1,317 lines).
- **What it adds for you:** ducking bends the knees; a nod is told apart from a bow if the neck has been fitted; the chest
  turns with your hands; the feet are given a walking rhythm from the bob of your head.
- **Off path.** `VRBodyInfer_Frame` returns at once unless the switch, its diagnostic or a recording is on
  (`src/r_data/vr_bodyinfer_input.cpp:528`), and the source answers "no" (`:747`).
- **It is off by default** (`:723`) and saved once set. It is in no menu: neither the engine's menus nor RS_Avatar's name
  it.
- **Who turns it on, in the engine's own repo:** the body-test launchers dated 1027 to 1109 in
  `tools/claude_bridge/desktop/`. The later ones, 1109p onward, pass `vr_body 2` and no `vr_bodyinfer`
  (`tools/claude_bridge/desktop/VR BODY TEST 1112p BODY LAG.bat:32`). RS_Avatar does not turn it on.

Because the setting is saved, one run of an old test launcher keeps it on in that ini for good. That would explain a body
that bends on one PC and not on another.

**It is probably on in the owner's own ini.** RS_Avatar quotes a lean of 0.07 m from "the owner's seated log", in a note
dated 2026-11-13 (`rs_avatar/zscript/gear/look.zs:427-428`). The engine only reports a lean when `vr_bodyinfer`
**and** `vr_body_anchor` are on (`src/r_data/vr_bodyinfer_input.cpp:1047-1049`,
`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:4036`, `:4062`, `src/scripting/vmthunks.cpp:10719-10724`), and the
launchers of that week set neither. Unless that log is older than the note, the switch was saved on. So the body he tests
with may bend, while a fresh install, a lost ini or a friend's PC gets the stiff one.

**Netplay:** LOCAL. Drawing only.

## 9. The torso inside the game (`p_vrtorso`)

This is the critical one for holsters. It is small, 597 lines, and separate from everything above.

- **When:** every tic, for every player, on every machine, straight after the hands are unpacked from the command
  (`src/playsim/p_user.cpp:2170-2174`).
- **What it reads:** head height, pitch and turn from the command; both hands from the command; the pawn's facing; four
  settings that travel to every machine: `vr_stand_eye`, `vr_seated`, `vr_main_left`, `vr_holster_reach`
  (`src/playsim/p_vrtorso.cpp:166-193`, `:239-276`, `src/d_netinfo.cpp:88-91`). Room units are fixed at 34 to the metre
  (`src/playsim/p_vrtorso.cpp:35`), so a player's own world scale cannot change it.
- **What it never reads:** the renderer, the clock, or this machine's private settings.

| It works out | Rule | Where |
|---|---|---|
| Seated or standing | Head under 83% of standing height for 70 tics means seated; over 92% for 35 tics means standing. `vr_seated` can force it | `src/playsim/p_vrtorso.cpp:39-42`, `:254-259` |
| Facing | Follows your stick one to one. Follows a jump of 20 degrees or more | `:290-300`, `:66` |
| Turning in your room | If your head is over 45 degrees off for 52 tics and your hands are free, the torso follows | `:322-340`, `:52-53` |
| Recentre by hand | Hold both hands at your chest for 14 tics with no grip or button | `:344-367`, `:69-72` |
| Neck, chest, hips | Fixed offsets, scaled by your standing height, held between 0.7 and 1.3 | `:76-79`, `:189`, `:390-397` |

Outputs are kept per player with room for prediction (`src/playsim/p_vrtorso.cpp:122-124`) and saved in savegames
(`:520-560`). On a new map, and while you are dead, only the facing starts over (`:248-250`). Everything is wiped when a new
game starts and when a player leaves (`src/g_level.cpp:507`, `src/g_game.cpp:2681`).

**A desktop player has no torso.** With no headset the command's head height is 0 and the torso stays invalid
(`src/playsim/p_vrtorso.cpp:239`).

**Who reads it:** holsters (`src/playsim/p_vrgear.cpp:380`, see `04`), the drawn heading (section 3), the seated pose
(section 10), the virtual stock (`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:5380`, see `03`) and RS_Avatar's
gear display (`rs_avatar/zscript/gear/look.zs:397-434`).

**Netplay:** SYNCED. No desync path was found in it by reading.

## 10. Sitting down

- The torso decides that you are seated (section 9).
- The `seated` source then puts the drawn hips at chair height and the feet in front, and blends over 0.6 s
  (`src/r_data/vr_body.cpp:3455-3511`).
- A game can say exactly where the chair is by giving its player class three variables: `VRSeatFrame` (an actor),
  `VRSeatHip` and `VRSeatFeet` (offsets) (`src/r_data/vr_body.cpp:3423-3453`). No class in the engine's scripts or in
  RS_Avatar has them. The hook is there for game packs, which this survey does not cover.
- **It gives no head, so on its own it does nothing.** It needs `vr_bodyinfer 1`.

`vr_seated` itself is in the REMA menu as SEATED PLAY (`wadsrc/static/zscript/ui/menu/remamenus.zs:407`).

**Netplay:** the decision is SYNCED; the pose is LOCAL.

## 11. The neck fit

- When you nod, your eyes move because they sit in front of the joint your head turns about. The fit measures that distance
  from about 20 seconds of head movement and saves three numbers as text in `vr_fit_neck`
  (`src/r_data/vr_bodyinfer_input.cpp:60-80`, `src/r_data/vr_bodyinfer_record.cpp:536-544`).
- With it saved, two things change: the body is sized by the height of your neck and not your eyes
  (`src/r_data/vr_rig.cpp:2403-2420`), and inference can tell a nod from a bow (`src/r_data/vr_bodyinfer_input.cpp:83`).
- It is empty by default. You run it by typing `vr_bodyinfer_neckfit`. **No menu runs it.** RS_Avatar had the same trouble
  with the body recorder and gave that one a menu, because "a headset cannot type" (`rs_avatar/MENUDEF.txt:121`).
- `README.md` says "Your neck is measured". The code measures it only after that console command.

## 12. The pawn that stands under your feet (`vr_body_anchor`)

Normally any head movement in your room moves the player in the game. With `vr_body_anchor 1` the player stands under your
*feet*, and a lean only moves the view (`src/r_data/vr_bodyinfer_input.cpp:1022-1036`). It works only in single player and
only with inference on (`:1047-1049`). Only the 1027 to 1109 test launchers turn it on. Default 0
(`:1038`).

Scripts can ask how far the lean is with `VRTorso.ViewLean()`, and RS_Avatar does, to draw holsters in the right place
(`rs_avatar/zscript/gear/look.zs:434`).

## 13. SlimeVR trackers

**The pieces.** A reader thread connects to SlimeVR's own program on this PC, port 21110
(`src/common/engine/i_solarxr.cpp:47-50`). The main loop checks it each frame (`src/d_main.cpp:1703`). It gives hips, chest,
thighs, shins and feet (`src/r_data/vr_bodyinfer_input.cpp:1283-1290`). A part whose tracker is not healthy is left to
inference (`:1207-1218`).

**The three switches.**

| Switch | Default | What it does | In a menu? |
|---|---|---|---|
| `vr_slime_enable` | off | Connects to SlimeVR | Yes, "SLIMEVR TRACKERS" (`wadsrc/static/zscript/ui/menu/remamenus.zs:429`) |
| `vr_body_trackers` | off | Lets the body use them (`src/r_data/vr_bodyinfer_input.cpp:1225`) | No |
| `vr_bodyinfer` | off | Runs the step that lines the trackers up with your room (`:528`, `:539`), and gives the head (section 7) | No |

So the menu entry connects the trackers and the body ignores them.

**Lining up.** The trackers' compass drifts, so it must be matched to the headset. That runs inside the inference step
(`:539`). `vr_slime_reset` gives a countdown to stand straight (`:506`, `:540`).

**In a netgame they are off.** The source refuses whenever input travels by command, which is every multiplayer game
(`:1225`, `src/QzDoom/qzdoom_common.cpp:145-148`). `README.md` opens with "Cross-platform netplay with full-body IK wired
with SlimeVR compatibility". Both exist. Not together.

**Netplay:** LOCAL.

## 14. What you see of yourself

`vr_avatar_ownbody` is 1 by default (`src/r_data/vr_avatar_pose.cpp:157`).

| Setting | From your own eyes |
|---|---|
| `vr_avatar_ownbody 0` | Arms and hands only (`:3505-3649`) |
| **`vr_avatar_ownbody 1`** or 2 | The whole body, with everything above the chest folded away (`:3444-3504`) |
| `vr_avatar_fullbody` (RS_Avatar's own) | Everything except the head |

- The head is always folded away for the wearer (`:3225-3247`).
- A body maker can hide more bones from the wearer by giving them a role that starts with `ownhide`
  (`:3457-3472`).
- RS_Avatar's `vr_avatar_headless`, on by default, also removes the model's head in *other* views, so the helmet can take
  its place (`:3657-3678`, `rs_avatar/CVARINFO.txt:121`).

**Two notes that disagree.** RS_Avatar's settings file says 1 means "the body, but only while it is actually posed", and
gives the reason: a rigid trunk under a moving head "reads as standing in a mannequin"
(`rs_avatar/CVARINFO.txt:186-192`). The engine shows it posed or not
(`src/r_data/vr_avatar_pose.cpp:3440-3445`) and dates that change 2026-10-16 (`:143-152`). With default settings the body is
not posed. So the default today is the mannequin that note describes.

## 15. Things worn on the body, and the helmet

- A script sets `WornOnBody` and `WornOnBone` on any actor and it is drawn at that bone
  (`wadsrc/static/zscript/actors/actor.zs:737-765`, `src/r_data/models.cpp:1775-1853`). `WornOfs`, `WornRot` and
  `WornScale` adjust the seat.
- If the body was not posed recently, the worn thing is drawn too small to see, not left floating
  (`src/r_data/models.cpp:1848-1853`).
- RS_Avatar's helmet is one of these, on the bone `head` (`rs_avatar/zscript/avatar/handler.zs:245-250`).
- `VRRig_SocketWorld` answers where a spot on the drawn body is, for the local player
  (`src/r_data/vr_rig.cpp:248-319`). It is a drawing answer. Game logic must use the torso in section 9.

**Netplay:** LOCAL. The script fields themselves are set by play code the same way on every machine.

## 16. Mirrors

Two kinds can show you: a mirror line in a map, and RS_Avatar's own mirror, which is a camera drawing into a picture
(`rs_avatar/zscript/avatar/mirror.zs:161`).

**By reading, neither shows your head or your helmet.** The poser decides "is this my own eyes?" from the engine's main
view, `r_viewpoint` (`src/r_data/vr_avatar_pose.cpp:3221-3223`). A mirror does not change the main view:

- a camera picture builds its own separate view (`src/rendering/hwrenderer/hw_entrypoint.cpp:786-788`);
- a mirror line sets "show the viewer" on the drawing's own copy (`src/rendering/hwrenderer/scene/hw_portal.cpp:680`,
  `:1094`);
- the main view is only filled in for the main picture (`src/rendering/hwrenderer/hw_entrypoint.cpp:817`), and no other
  assignment to it was found outside the old software renderer.

So in a mirror the poser still answers "yes, my own eyes" and folds away everything above the chest. The helmet rides the
folded head bone, scale and all (`src/r_data/vr_rig.cpp:172`, `src/r_data/models.cpp:1799`), so it shrinks away too.
The comment above the test says the opposite: "a mirror -> camera is the mirror's own actor -> drawn"
(`src/r_data/vr_avatar_pose.cpp:3204`).

One picture of the RS_Avatar mirror would settle it. `vr_avatar_fullbody 1` would bring back the neck but not the head.

## 17. Other players' bodies

RS_Avatar spawns one body for every player and gives every one role 1
(`rs_avatar/zscript/avatar/handler.zs:50`, `:109`, `:127`). It also hides the player's normal sprite
(`:182`). So what a friend sees of you is this body or nothing.

| Part of a friend | What drives it on your screen | Right? |
|---|---|---|
| Which body, and its data | His own choice, by actor class | Yes |
| Floor height | His feet (`src/r_data/vr_rig.cpp:1744-1745`) | Yes |
| **Left, right, forward, back** | **Your** eye position (`src/r_data/vr_rig.cpp:2482-2485`) | **No** |
| **Facing** | **Your** heading (`src/r_data/vr_rig.cpp:2478`) | **No** |
| **Size** | **Your** eye above **his** floor (`src/r_data/vr_rig.cpp:2282`, `:1754-1764`) | **No** |
| Hands | His real hands, from the command (`src/r_data/vr_rig.cpp:887-912`) | Yes, but see handedness below |
| Fingers | His grip, trigger and thumb values (`src/r_data/vr_rig.cpp:914`) | Yes |
| Spine and legs | Rest pose, always (section 7, gate 2) | Stiff |

Nothing on this path checks whose body it is. The function's only test is the role number (`src/r_data/vr_rig.cpp:2237`).

**What you would see:** a second body standing inside yours, turning with your head, its arms stretching to wherever your
friend's hands are. It comes and goes: the actor stays at his feet (`rs_avatar/zscript/avatar/handler.zs:125`),
so it is drawn only while the spot where he really stands is in view. His helmet rides his drawn head, so it comes to your
head too. If he stands far below or above you, his body disappears, because the eye height test fails (`:2288-2295`).

**The engine's own note agrees.** Above the heading code: "ONE PLAYER'S WORTH OF STATE, deliberately: this is the local
wearer's body" (`src/r_data/vr_rig.cpp:1519-1521`). It adds that a second body would be wrong "but invisible because no
second body exists yet". One does now. Two other places do check the owner: the spine solver
(`src/r_data/vr_body.cpp:815-816`) and the hands (`src/r_data/vr_avatar_pose.cpp:2011-2019`).

**A side effect on your own body.** The "tallest eye" memory is one shared number (`src/r_data/vr_rig.cpp:2353-2378`). A
friend on a lower floor makes "my eye above his floor" large. If his body is the first one drawn in a frame for a second,
your own body grows and stays that size for the level.

**What the mod says.** Its own comment expects this feature to be missing: "Only the local player's avatar is ever POSED...
so the others simply stand in their rest pose. That is also how other players' bodies arrive later"
(`rs_avatar/zscript/avatar/handler.zs:47-49`). `README.md` and `docs/FEATURES.md:118` say everyone else sees
your body and helmet.

**What the netplay tests cover.** The hand test compares a friend's hand distance from his own feet
(`src/r_data/vr_avatar_pose.cpp:2118-2126`). It would pass with the body in the wrong place.

**Handedness.** Which of his hands is the right one is taken from *your* control scheme
(`src/r_data/vr_rig.cpp:907`). The comment admits it: "handedness is not sent" (`:824-825`). That is out of date.
`vr_main_left` does travel now (`src/d_netinfo.cpp:90`) and the game's torso uses it (`src/playsim/p_vrtorso.cpp:181`).
His hands and his gun still land in the right places. But the body reaches for them with the wrong arms, so a left-handed
friend is drawn with his **arms crossed**, a right hand where his left hand is (`src/r_data/vr_avatar_pose.cpp:472`,
`:2130-2135`).

**Cost.** Each extra body is a full arms-and-fingers solve per draw. There is no distance limit and no cheaper version.

**Netplay class:** LOCAL. Wrong on the screen, harmless to the game.

## 18. Recording and replaying a body

Four recorders touch this area. They do different jobs.

| Recorder | What it saves | Works in co-op? | Used by |
|---|---|---|---|
| `vr_bodyinfer_record` | Head, hands and trackers, every headset frame, into `Documents/bodytakes` | Local | RS_Avatar's menu (`rs_avatar/MENUDEF.txt:125-129`) |
| `vr_replay_record`, `vr_replay_play` | Hands and head, one text row per tic, fed back through the command | Yes | Linux rig, netplay tests (`src/playsim/p_vrreplay.cpp:32-34`) |
| `ghost_record`, `ghost_play` | A whole player's commands | Yes | `src/playsim/p_vrghost.cpp:56-58` |
| VR demos | The pawn's VR fields, inside a normal Doom demo | Single player only | `src/playsim/p_vrdemo.cpp` |

Commands for the first: `vr_bodyinfer_record start <name>`, `mark <label>`, `stop`
(`src/r_data/vr_bodyinfer_record.cpp:546-576`); `vr_bodyinfer_take <name> <seconds>` counts down and stops by itself
(`:518`); `vr_bodyinfer_replay <name>` runs the maths over a take with no headset (`:586`); `vr_bodyinfer_synth` makes a
fake take (`:920`); `vr_bodyinfer_fit` fits the neck from a take (`:1195`). The file is 1,273 lines.

The recorder menu entries work even with `vr_bodyinfer` off, because recording alone wakes the inference step
(`src/r_data/vr_bodyinfer_input.cpp:528`).

## 19. How a new body is added

1. **Model.** Any format with bones works. Source models load as they are. See report 15.
2. **Measure it.** `tools/avatar/measure_avatar.py` writes the `.avatar` file: arm lengths, finger axes, palm, height, leg
   and torso sizes, and which bone is which.
3. **Name it** in a `VRAVATAR` lump (`src/r_data/vr_avatar.cpp:451-510`). A later lump with the same name replaces an
   earlier one (`:495-508`).
4. **Actor and MODELDEF.** An actor class with a model. RS_Avatar's base class is `RSA_AvatarBase`
   (`rs_avatar/zscript/avatar/actor.zs:16`).
5. **Check it.** `vr_avatars` loads every body and prints what is wrong (`src/r_data/vr_avatar.cpp:1247`).
   `vr_avatar_dump <name>` prints every number (`:1286`).

| Bone roles | Needed? | Evidence |
|---|---|---|
| Hand, forearm, upper arm, clavicle, both sides; pelvis, chest, head | Yes, or the body is refused | `src/r_data/vr_avatar.cpp:797-800`, `:852` |
| Thigh, calf, foot, both sides | All or none. With none the legs are not posed | `src/r_data/vr_avatar.cpp:833-845` |
| Fingers | Optional (`tier NoFingers`) | `src/r_data/vr_avatar.cpp:583-587` |
| Twist bones, `ownhide...` | Optional | `src/r_data/vr_avatar_pose.cpp:3541-3548`, `:3464` |

If the model is exported again and its bones move, the engine compares bone names and says so once
(`src/r_data/vr_avatar_pose.cpp:1522-1555`).

RS_Avatar ships five bodies in its `VRAVATAR` lump and data files for seven; `doomslayer_lowpoly` and
`lillwasa_doomguy` were retired (`rs_avatar/HANDOFF_2026-10-28.md:28`).

## 20. Joint drive

`src/r_data/model_jointdrive.cpp` (1,079 lines, plus headers of 81 and 415) lets a script move a bone of a gun or a prop at
draw time: a slide, a bolt, a steering wheel. It runs just before the avatar poser (`src/r_data/models.cpp:4560`,
`:4616`). When nothing uses it the cost is one compare per draw (`src/r_data/model_jointdrive.h:26-29`). It does not take
part in the body.

**Nobody uses it.** None of its 11 script functions (`src/r_data/model_jointdrive.cpp:662-1070`) is called in the engine's
own scripts, its tools, RS_Avatar, RS_Radiance or RS_Ballistics, and DoomXR has none of them. It shares its hand maths with
the live hand drives in `03` (`src/r_data/model_jointdrive.cpp:64`, `:479`), so the two go or stay together. Outside weapon
packs were not read.

## 21. The self-test

`vr_rig_selftest` on the console proves the rig's arithmetic and prints PASS or FAIL
(`src/r_data/vr_rig_selftest.cpp:1668-1709`, 1,709 lines). It covers grip frames, both arm solvers, legs, spine, stepping
and the elbow push. It needs no headset. Two of the tests (T33, T34) check every loaded body. **It has no test with two
players in it**, which is where section 17's fault would show.

---

## Settings

None of the engine settings below existed in DoomXR. "In a menu?" means the engine's own menus, unless it says RS_Avatar.

### Settings that decide what you see

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? |
|---|---|---|---|---|---|---|
| `vr_body` | 2 | yes | no | 0 none, 1 spine, head and arms, 2 adds legs. **Idle without `vr_bodyinfer`** | `src/r_data/vr_body.cpp:806` | REMA menu |
| `vr_bodyinfer` | off | yes | no | Feeds the solver from head and hands | `src/r_data/vr_bodyinfer_input.cpp:747` | no |
| `vr_avatar_ownbody` | 1 | yes | no | What you see of yourself (section 14) | `src/r_data/vr_avatar_pose.cpp:3445` | RS_Avatar |
| `vr_body_hide_point` | 0 | yes | no | Where the hidden neck folds to: 0 chest, 1 its own place | `src/r_data/vr_avatar_pose.cpp:3479` | no |
| `vr_avatar_keep_clavicle` | on | yes | no | Arms-only mode keeps the collar bones | `src/r_data/vr_avatar_pose.cpp:3536` | no |
| `vr_avatar_armik` | on | yes | no | Solve the arms at all | `src/r_data/vr_avatar_pose.cpp:2978` | no |
| `vr_arm_solver` | 0 | yes | no | 0 FRIK, 1 RS | `src/r_data/vr_armsolver.cpp:321` | no |
| `vr_arm_clear_torso` | on | yes | no | Push elbows out of the body | `src/r_data/vr_avatar_pose.cpp:2982` | no |
| `vr_avatar_armk_ref` | off | yes | no | Size the arm maths from standing height | `src/r_data/vr_avatar_pose.cpp:1828` | no |
| `vr_avatar_reach_max` | 1.0 | yes | no | Share of arm length a free hand may use | `src/r_data/vr_avatar_pose.cpp:2289` | no |
| `vr_gun_full_reach` | on | yes | no | A hand holding a gun ignores that limit | `src/r_data/vr_avatar_pose.cpp:2293` | no |
| `vr_hand_wall` | on | yes | no | Stop hands at walls | `src/r_data/vr_avatar_pose.cpp:2455` | no |
| `vr_avatar_mod_hands` | on | yes | no | Let a gun bring its own hands (see `03`) | `src/r_data/vr_rig.cpp:1057` | no |
| `vr_avatar_head_invert_pitch` | off | yes | no | Head tilt the other way | `src/r_data/vr_avatar_pose.cpp:3350` | no |
| `vr_avatar_head_invert_roll` | off | yes | no | Head tilt the other way | `src/r_data/vr_avatar_pose.cpp:3351` | no |

### Facing

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? |
|---|---|---|---|---|---|---|
| `vr_body_simtorso` | on | yes | no | Face where the game's torso faces | `src/r_data/vr_rig.cpp:1614` | no |
| `vr_body_turnahead` | on | no | no | Add stick turn the game has not seen yet | `src/r_data/vr_rig.cpp:1645` | no |
| `vr_body_yaw_deadzone` | 45.0 | yes | no | Degrees of head turn before the old follow rule moves. No effect while the torso is valid | `src/r_data/vr_rig.cpp:1581` | no |
| `vr_body_yaw_follow` | 6.0 | yes | no | Speed of the old follow rule. Same | `src/r_data/vr_rig.cpp:1585` | no |
| `vr_body_yaw_maxneck` | 100.0 | yes | no | Limit of the old follow rule. Same | `src/r_data/vr_rig.cpp:1592` | no |

### Height, seat and room

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? |
|---|---|---|---|---|---|---|
| `vr_stand_eye` | 0.0 | yes | yes | Your standing eye height in metres. 0 means 1.62 assumed | `src/playsim/p_vrtorso.cpp:179` | no |
| `vr_stand_eye_auto` | on | yes | no | Raise it by itself when you stand still and taller | `src/r_data/vr_rig.cpp:472` | REMA menu |
| `vr_seated` | -1 | yes | yes | -1 decide by height, 0 always standing, 1 always seated | `src/playsim/p_vrtorso.cpp:180` | REMA menu |
| `vr_main_left` | off | yes | yes | Left-handed. **Overwritten from `vr_control_scheme`** | `src/playsim/p_vrtorso.cpp:181` | REMA menu |
| `vr_holster_reach` | 1.0 | yes | yes | How far a holster reaches for your hand (see `04`) | `src/playsim/p_vrtorso.cpp:171` | no |
| `vr_seat_pose` | on | yes | no | Draw a seated pose | `src/r_data/vr_body.cpp:3472` | no |
| `vr_seat_place` | on | yes | no | Let a game place the seat | `src/r_data/vr_body.cpp:3426` | no |
| `vr_fit_neck` | "" | yes | no | Fitted neck offset, three numbers | `src/r_data/vr_bodyinfer_input.cpp:68` | no |
| `vr_body_anchor` | 0 | yes | no | Pawn stands under your feet | `src/r_data/vr_bodyinfer_input.cpp:1049` | no |

### Trackers

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? |
|---|---|---|---|---|---|---|
| `vr_slime_enable` | off | yes | no | Connect to SlimeVR | `src/common/engine/i_solarxr.cpp:435` | REMA menu |
| `vr_slime_port` | 21110 | yes | no | Its port | `src/common/engine/i_solarxr.cpp:436` | no |
| `vr_body_trackers` | off | yes | no | Let the body use trackers | `src/r_data/vr_bodyinfer_input.cpp:1225` | no |

### Unused or old

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? |
|---|---|---|---|---|---|---|
| `vr_rig_hold_weapons` | off | yes | no | Old way to place a held gun | `src/r_data/vr_rig.cpp:2632` | no |
| `vr_gun_anchor_hand` | off | no | no | Put the hand on the gun's own grip (see `03`) | `src/r_data/vr_avatar_pose.cpp:2176` | no |

### Debug only

None of these is saved. RS_Avatar's menu shows `vr_rig_debug` and `vr_rig_fake`; no other menu shows any.

| Setting | Default | What it prints or fakes | Read at |
|---|---|---|---|
| `vr_body_diag` | off | Body lines on the console | `src/r_data/vr_avatar_pose.cpp:3718` |
| `vr_bodyinfer_diag` | off | Inference lines, and wakes the step | `src/r_data/vr_bodyinfer_input.cpp:528` |
| `vr_bodyinfer_yawcheck` | off | Compares headings | `src/r_data/vr_bodyinfer_input.cpp:573` |
| `vr_bodyinfer_fakedrop` | 0.0 | Fake a duck, metres | `src/r_data/vr_bodyinfer_input.cpp:763` |
| `vr_bodyinfer_fakelean` | 0.0 | Fake a lean, metres | `src/r_data/vr_bodyinfer_input.cpp:906` |
| `vr_body_fade_s` | 0.2 | Blend time of a body part, seconds | `src/r_data/vr_body.cpp:432` |
| `vr_body_fake` | off | The `desk` source (ten more `vr_body_fake_*` numbers go with it, `src/r_data/vr_body.cpp:122-131`) | `src/r_data/vr_body.cpp:249` |
| `vr_body_ab` | off | Proves the arms do not move when the body switches on | `src/r_data/vr_avatar_pose.cpp:3811` |
| `vr_body_lagdiag` | 0 | Body lag figures | `src/r_data/vr_body.cpp:2009` |
| `vr_seat_debug` | off | Seated pose lines | `src/r_data/vr_body.cpp:1960` |
| `vr_seat_fake` | off | Pretend to be seated | `src/r_data/vr_body.cpp:3474` |
| `vr_torso_diag` | off | Game torso, once a second | `src/playsim/p_vrtorso.cpp:402` |
| `vr_rig_debug` | 0 | Rig drawing | `src/r_data/vr_rig.cpp:1336` |
| `vr_rig_fake` | off | Fake hands at a desk (twelve more `vr_rig_fake_*` numbers, `src/r_data/vr_rig.cpp:560-571`) | `src/r_data/vr_rig.cpp:737` |
| `vr_slime_debug` | off | Tracker data | `src/common/engine/i_solarxr.cpp:440` |
| `vr_slime_markers` | off | Draw trackers in the world | `src/r_data/vr_rig.cpp:1291` |
| `vr_avatar_scale_diag` | off | Body size | `src/r_data/vr_rig.cpp:2428` |
| `vr_avatar_bone_diag` | off | Bones | `src/r_data/vr_avatar_pose.cpp:1151` |
| `vr_avatar_hand_diag` | off | Hands | `src/r_data/vr_avatar_pose.cpp:2545` |
| `vr_gun_anchor_diag` | off | Gun anchor | `src/r_data/vr_avatar_pose.cpp:2347` |
| `vr_remotehands_diag` | off | A friend's hands, once a second | `src/r_data/vr_avatar_pose.cpp:2111` |

### Settings that RS_Avatar brings

They live in `rs_avatar/CVARINFO.txt`, are saved by the mod, and are per player. The engine looks them up by
name, always this machine's copy.

| Setting | Default | What it does | Read by the engine at |
|---|---|---|---|
| `vr_avatar` | `c_doom_marine` | Which body you wear. `none` is off | `src/r_data/vr_rig.cpp:2244` |
| `vr_fit_height` | 0 | Standing eye height in metres for the **drawn** body. Set by "measure" in RS_Avatar's menu (`vr_avatar_setheight`, `src/r_data/vr_rig.cpp:350`) | `src/r_data/vr_rig.cpp:2326` |
| `vr_fit_armspan` | 0 | Wrist to wrist in metres | `src/r_data/vr_avatar_pose.cpp:1851` |
| `vr_avatar_fullbody` | off | See everything but the head from inside | `src/r_data/vr_avatar_pose.cpp:3445` |
| `vr_avatar_headless` | on | Other views lose the model's head, so the helmet replaces it | `src/r_data/vr_avatar_pose.cpp:3657` |
| `vr_avatar_helmet` | on | Wear the helmet | Script only (`rs_avatar/zscript/avatar/handler.zs:245`) |
| `rsa_helmet_eyefade_near`, `_far` | 4, 14 | Dissolve the helmet close to the eye | `src/r_data/models.cpp:768-770` |
| `rsa_body_lookdown_fade` and four more | on | Thin out your own torso when you look down | `src/r_data/models.cpp:806-811` |
| `vr_mirror` and seven more | off | The mirror | Script only (`rs_avatar/zscript/avatar/mirror.zs`) |

---

## Lumps and script functions

| Lump | What it holds | Read at |
|---|---|---|
| `VRAVATAR` | Body names: actor and data file | `src/r_data/vr_avatar.cpp:451-520` |
| `.avatar` files | One body's measurements | `src/r_data/vr_avatar.cpp:565-757` |
| `VRBODYSOCKET` | Named spots on a body | `src/r_data/vr_avatar.cpp:1083`, see `04` |
| `VRHANDPOSE`, `VRHANDFIT`, `VRWEARFIT` | Hand shapes and fits | `src/r_data/vr_avatar.cpp:136`, `:376`, `:411`, see `03` |
| `vrhandcurl.txt` | How fingers close | Ships in `wadsrc/static/vrhandcurl.txt` |
| `vrbody.txt` | Optional stepping numbers. None ships | `src/r_data/vr_body.cpp:2139` |

A body, in full:

```
// VRAVATAR
avatar my_marine
{
	actor  "MyMarineBody"
	data   "models/my_marine/my_marine.avatar"
}
```

```
// ZScript. RS_Avatar does the spawning when vr_avatar is "my_marine".
class MyMarineBody : RSA_AvatarBase {}
```

| Script function | What it gives | Netplay | Used by |
|---|---|---|---|
| `VRTorso.Valid(pnum)`, `.Yaw(pnum)` | The game's torso | SYNCED. Safe in game logic | RS_Avatar |
| `VRTorso.Anchor(pnum)` | Its neck point | SYNCED | No caller found |
| `VRTorso.Get(pnum)` | Same, with neck, chest and hips | SYNCED | RS_Avatar's retired files only |
| `VRTorso.StandEye(pnum)`, `.SeatedEye(pnum)` | Heights in metres | SYNCED | No caller found |
| `VRTorso.RecenterCount(pnum)` | Goes up on each recentre | SYNCED | RS_Avatar |
| `VRTorso.ViewLean()` | This machine's lean | **LOCAL. Drawing only** | RS_Avatar |
| `VRTorso.Freeze(pnum, tics)` | Nothing. The function is empty | - | RS_Avatar's retired files only |
| `VRAvatarTable.SocketWorld(pnum, role, ofs)` | Where a spot on the drawn body is | **LOCAL. Drawing only** | RS_Avatar's retired files only |
| `VRAvatarTable.BodyYaw()` | The drawn heading | **LOCAL. Drawing only** | RS_Avatar's retired files only |
| `VRAvatarTable.EyeAboveFloor(floorZ)` | Your eye height | **LOCAL. Drawing only** | RS_Avatar's fit mode |
| `VRAvatarTable.ActorName(name)` | The class of a named body | Same everywhere if the same mods are loaded | RS_Avatar |
| `VRAvatarTable.Count()`, `.NameAt(i)` | The list of bodies | Same | No caller found |

Correct use of the torso in game logic:

```
// play code: is this point within half a metre in front of the player's chest?
bool ok; double yaw; Vector3 neck, chest, pelvis;
[ok, yaw, neck, chest, pelvis] = VRTorso.Get(pnum);
if (ok && (chest - spot).Length() < 17) { ... }
```

`ok` is false for a desktop player. Handle that case.

---

## What looks wrong

Most serious first. Nothing was fixed.

### W1. In co-op, a friend's body is drawn at your own head (by reading)

Section 17 has the evidence. The body's place, facing and size all come from this machine's eye
(`src/r_data/vr_rig.cpp:2282`, `:2478`, `:2482-2485`), for every body. Nothing checks the owner.
*What you see:* an extra body inside yours, arms stretched to your friend's hands. *Settles it:* one screenshot from the
Linux rig with two players and RS_Avatar loaded.

### W2. "FULL BODY" in the menu changes nothing by default

`vr_body` waits for `vr_bodyinfer`, which is off, saved, and in no menu (`src/r_data/vr_body.cpp:842-852`,
`src/r_data/vr_bodyinfer_input.cpp:723`; menu at `wadsrc/static/zscript/ui/menu/remamenus.zs:411`).
*What you see:* a stiff trunk and straight legs whatever you pick, with your eyes sinking into the chest when you duck.
`README.md:24`, `:43`, `:147` and `docs/FEATURES.md:115-116` describe the bending body as what a player gets. It may well bend
on the owner's PC, where the switch looks to have been saved on (section 8).

### W3. The mirror hides your head and helmet (by reading)

Section 16. RS_Avatar's own menu promises the helmet "in the mirror and to other players too"
(`rs_avatar/MENUDEF.txt:74-75`). *What you see:* a body with nothing above the chest. *Settles it:* one picture of the RS_Avatar mirror.

### W4. The SlimeVR menu entry does not reach the body

One of three switches (section 13). *What you see:* "connected" trackers and a body that ignores them. In co-op they are off
by design, which neither the menu nor the README says.

### W5. LEFT-HANDED in the REMA menu undoes itself

The menu writes `vr_main_left` (`wadsrc/static/zscript/ui/menu/remamenus.zs:406`). The engine sets it back from
`vr_control_scheme` each time a command is built in VR (`src/r_data/vr_rig.cpp:460-469`). *What you see:* the switch snaps
back. The setting that works is CONTROL SCHEME.

### W6. A left-handed friend is drawn with his arms crossed

Section 17. His handedness is on the wire now, and this code still uses yours (`src/r_data/vr_rig.cpp:907`,
`src/r_data/vr_avatar_pose.cpp:472`, `:2130`). His hands and gun are in the right places; the arms reach across to them.

### W7. A friend standing lower than you can make your own body bigger

Section 17, "a side effect". Same cause as W1. Setting your height in RS_Avatar's menu avoids it.

### W8. Arm maths changes size as you duck

Section 4. The fix is written and off (`src/r_data/vr_avatar_pose.cpp:141`).

### W9. A default that contradicts its own note

RS_Avatar's note says the inside view shows the body only when posed. The engine shows it always (section 14). With W2 that
is a rigid trunk under a moving head.

### W10. Stale comments and messages

| Where | Says | Code does |
|---|---|---|
| `src/r_data/vr_avatar_pose.cpp:3204` | A mirror draws the head | See W3 |
| `src/r_data/vr_rig.cpp:824-825` | Handedness is not sent | It is, `src/d_netinfo.cpp:90` |
| `src/r_data/vr_body.cpp:2145-2147`, `:2226-2229` | Without `vrbody.txt`, feet do not step | They do. The numbers are worked out from the leg (`:2379`, `:2105-2121`) |
| `src/r_data/vr_avatar_pose.cpp:3441-3443` | `vr_body` off "is the normal state" | `vr_body` is 2 by default (`src/r_data/vr_body.cpp:107`) |

**Desync check for reports 05 and 06.** No path was found from the drawn body, inference, trackers or the rig into game
state. The torso reads the command and shared settings only. One thing to pass on: `VRAvatarTable.SocketWorld`,
`BodyYaw`, `EyeAboveFloor` and `VRTorso.ViewLean` are callable from play code and give a different answer on each machine.
Their comments warn about it (`wadsrc/static/zscript/doombase.zs:3416`, `:3558`), the compiler does not. The only live
callers found are RS_Avatar's gear display and its fit mode (`rs_avatar/zscript/gear/look.zs:434`,
`rs_avatar/zscript/avatar/fitmode.zs:372`).

---

## Doubles and leftovers

### Systems that overlap

| Question | Answers in the code | Which wins | How known |
|---|---|---|---|
| Which way does the body face? | Old head follow; inference; the game's torso; a tracker | The game's torso, by default and with inference on | Order of writes in one function (section 3) |
| Where are the hips? | Inference; tracker; seated source; the game's torso hint | Nobody by default. When fed: tracker, seated, inference, in that order | Priorities 20, 15, 10 (`src/r_data/vr_bodyinfer_input.cpp:1301-1303`, `src/r_data/vr_body.cpp:525`) |
| Is the player seated? | The game's torso; the drawn body copies it | The game's torso | `src/r_data/vr_body.cpp:3472`, `:3491` |
| Neck offset | Fixed 10 cm back and down in the game's torso; fitted numbers for the drawn body | Both, each for its own body | `src/playsim/p_vrtorso.cpp:48-49`, `src/r_data/vr_bodyinfer_input.cpp:62` |
| Arms | FRIK; RS | FRIK | `src/r_data/vr_armsolver.cpp:40` |
| Head tilt | An older direct tilt; the solver's chain | The old tilt by default, the chain when posed | `src/r_data/vr_avatar_pose.cpp:3260-3264` |

### Five ideas of how tall you are

| Height | Decides | How it is measured |
|---|---|---|
| `vr_stand_eye` | Seated or standing, and holster heights, on every machine | Raised by itself after 2 s still and upright; `vr_stand_eye_measure` (`src/r_data/vr_rig.cpp:452-507`, `:510`) |
| `vr_fit_height` | Size of the drawn body | RS_Avatar's menu |
| "Tallest held" | Size of the drawn body when the one above is 0 | One second at a height, per level (`src/r_data/vr_rig.cpp:2353-2381`) |
| Head-crouch height | When ducking presses CROUCH | Tallest ever seen, sinking 1 cm a second while you are not ducked (`src/playsim/rs_headcrouch.cpp:50-51`) |
| `vr_height_adjust` | Added to your eye everywhere | A slider |

Measuring yourself in RS_Avatar's menu sets only the second. The holsters keep using the first. On a player shorter than
1.62 m eye height the first is never raised by itself; the comment calls that a "KNOWN MISS"
(`src/r_data/vr_rig.cpp:420-423`). See `01`, section 8, for the crouch one, which can stick.

### CUT? candidates

| What | Lines | Evidence 1 | Evidence 2 |
|---|---|---|---|
| Joint drive, all of `src/r_data/model_jointdrive.*` | 1,575 in three files, plus its script functions | None of its 11 script functions has a caller in the engine, its tools or the three mods in scope | Not in DoomXR, so no older mod can expect it. **Cannot go alone:** it shares code with the hand drives in `03` |
| `VRAvatarTable.SocketWorld` and `.BodyYaw` | About 115 (`src/r_data/vr_rig.cpp:237-319`, `src/scripting/vmthunks.cpp:10556-10592`) | The only callers are in RS_Avatar's `reference/retired_*` folder | `VRTorso` replaced them for anything the game decides; the comment at `wadsrc/static/zscript/doombase.zs:3557-3560` says to ask there |
| `VRTorso.Freeze` | About 12 (`src/playsim/p_vrtorso.cpp:507-510`, `src/scripting/vmthunks.cpp:10847-10854`, one line in `doombase.zs`) | The function body is empty | The only callers are in RS_Avatar's `reference/retired_*` folders |
| Role 2 placement under `vr_rig_hold_weapons` | About 30 (`src/r_data/vr_rig.cpp:2632-2659`) and the setting | Off by default, and nothing in the engine, its launchers or RS_Avatar's scripts sets it | The comment there calls it the older placement; held guns are placed in `models.cpp` now (see `03`) |

### MOVE OUT

| What | Lines | Why |
|---|---|---|
| The chair hook in the seated pose (`VRSeatFrame` and friends, `vr_seat_place`) | About 45 (`src/r_data/vr_body.cpp:3413-3453`) and one setting | It works, and its own note says it was made for one game, Lucky & Wild (`:3396`). No class in the engine's scripts or RS_Avatar has the three variables it looks for (`:3427-3431`) |

**Not a CUT?, though off:** `vr_arm_solver 1`, `vr_body_anchor`, `vr_avatar_armk_ref`, `vr_slime_*`. Each is finished work
waiting for a headset session, not a failed attempt. Together the first three are about 300 lines.

**The old follow rule** (`src/r_data/vr_rig.cpp:1575-1593`) looks dead and is not. It is what a desktop player's body uses,
and its three settings feed inference.

---

## Not settled

| Question | What would settle it |
|---|---|
| Is W1 what a second player really sees? | A two-player screenshot from the Linux rig with RS_Avatar loaded |
| Does the mirror show a headless body (W3)? | One picture of the RS_Avatar mirror |
| Is `vr_bodyinfer` on in your own saved settings? | The line `vr_bodyinfer` in `doomxr.ini` on your PC |
| What a body costs per frame, and what a second player's costs | The performance log with one and two bodies in view. No figure is quoted here because none was measured |
| Does the bending body feel right enough to be the default? | A headset session. The source cannot answer it |
| FRIK or RS arms | Item 18 of the 1027 test list |
