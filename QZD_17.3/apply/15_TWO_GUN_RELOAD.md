# Two-gun hand reload on stock QuestZDoom 17.3

2026-12-23. Answers `Forge2/docs/PROMPT_TWO_GUN_RELOAD.md`. Read from source at tag `qzd17.3` (engine 9afc7509, Quest wrapper acb37cd3). Nothing was run in the game; no sketch here has been compiled.

## Page one

Two guns can both be reloaded by hand on stock QuestZDoom 17.3, with no engine change. The engine’s two-handed hold does not have to be beaten to do it: the reload below never touches the grip, so the hold only ever starts by accident, and the accident can be made harmless.

Nothing here was run. Every engine claim comes from reading the source at tag `qzd17.3`, and the kit and BD Reloaded claims from reading their code.

### The way I recommend: the belt

A fresh magazine stands in front of each hip. A gun is loaded by pushing it down onto its magazine. No button, no grip, no free hand.

### What it feels like with two pistols

1. Both pistols run dry. The slides stay back.
2. Sweep your hands outward. The empty magazines fly out sideways. The kit already does this today (`forge2/kit/tricks.zs:55-61`).
3. Drop your hands to your belt. A magazine stands in front of each hip. Push each pistol down onto its own magazine. It goes in while still about 6 cm short, as your free-hand reload does now, and that hand buzzes.
4. Bring the guns back up. Each slide runs home on the way up. Lift slowly and the first trigger pull closes it instead.

Either hand can do this alone, or both at the same moment. Each gun keeps its own count.

For a magazine that still has rounds in it: point the muzzle at the ceiling for a quarter of a second. The magazine slides out with its rounds in it, and you go to the belt as above. This move is new and is the part I am least sure he will like.

The easy ways stay exactly as they are: the stock reload button loads both guns, and a flick down or pointing down with the trigger loads that hand’s gun. One gun with a free hand is not touched at all.

### Why the two-handed hold is not in the way

The hold starts only when the off hand’s grip is pressed with the two controllers under 50 cm apart (`gl_openvr.cpp:1717-1728`). The belt reload never uses the grip.

When it does start by accident with two guns out, this is what he sees today: the left gun vanishes and stops firing, and the right gun swings to point at the left hand and shoots along that line. It ends when he lets go of the grip.

Three fixes in the kit make that harmless, smallest first:

1. The left gun keeps firing. About ten lines.
2. The left gun stays visible. It is drawn through the right hand instead, placed at the left hand every frame.
3. On a PC, the right gun keeps its own aim, drawn and fired.

### What it costs

- New kit work: a belt on the body, a belt path in the three loaders, one drawing routine, and one extra MODELDEF block per gun from the generator.
- While the grip is squeezed, the left gun is drawn from hand places one frame old. At a fast hand that is about 1 cm.
- On Quest the right gun’s swing cannot be undone. The engine overwrites the only copy of the hand’s own direction there.
- The belt has to guess where his hips are. With RSQ Tactical Rig loaded it uses the Rig’s own hips. Without it, one slider, Belt height, fixes a wrong guess.
- It is local only. It does not stay in step in a netgame.

### What I am not sure of

- The drawing maths was checked offline against a copy of the engine’s matrix chain, not in the headset.
- Where the two magazines should stand, and whether pointing at the ceiling ever happens by accident in a fight.
- Which control SteamVR reports as the grip on his controllers. A source comment says the Index A button shares the grip’s id (`gl_openvr.cpp:1584`).
- The kit’s newest changes are not compiled, so every kit line number here is from the text as it stands.

## The latch, proven

The latch is one C++ global, `weaponStabilised` (`src/QzDoom/qzdoom_common.cpp:19`). It has two writers and seven readers on PC.

Short names below: `gl_openvr.cpp` is `src/rendering/gl/stereo3d/gl_openvr.cpp`, `hw_weapon.cpp` is `src/rendering/hwrenderer/scene/hw_weapon.cpp`, `hw_vrmodes.cpp` is `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp`, `p_pspr.cpp` is `src/playsim/p_pspr.cpp`, `models.cpp` is `src/r_data/models.cpp`. Quest lines are in the wrapper’s `VrInputDefault.cpp` unless a file is named.

### How it goes on and off

| Fact | PC | Quest |
| --- | --- | --- |
| Tested only in a level, with no menu open and not paused | `gl_openvr.cpp:1704` | `:121`, the wrapper’s own menu test |
| Goes on when the off grip goes down with the controllers under 0.50 m apart | `gl_openvr.cpp:1709-1724` | `:123-138` |
| Goes off when the off grip comes up. No distance test | `gl_openvr.cpp:1725-1727` | `:139-141` |
| Needs `vr_two_handed_weapons`, on by default | `gl_openvr.cpp:1717`; `hw_vrmodes.cpp:119` | `:131` |
| Looks at no weapon. Two pistols trip it as a rifle does | nothing in `gl_openvr.cpp:1704-1728` reads a weapon | `:121-142` |
| Setting turned off while latched: stuck on, because the release test sits inside the same `if` | `gl_openvr.cpp:1717` | `:131` |
| Grip released with a menu open or the game paused: stuck on. The block is skipped but the old button state is still saved | `gl_openvr.cpp:1704`, `:2271-2272` | `:121`, `:567-568` |
| Never cleared by a new map, death or a loaded game. The only writers are the two lines above | `gl_openvr.cpp:1723`, `:1726` | `:137`, `:140` |

A stuck latch is cleared by one squeeze and release of the off grip in play, at any distance.

### What it changes

| Effect | PC | Reads | Quest |
| --- | --- | --- | --- |
| The main hand’s drawn yaw and pitch become the line from hand to hand. Roll stays the controller’s | `gl_openvr.cpp:1742-1755`, used at `:1294-1300` | the global | same: `:163-176` |
| Every shot of the main gun follows that line, because attacks ask `AttackDir`, which builds the hand matrix when called | `hw_vrmodes.cpp:390-420`; `p_map.cpp:4796-4798`; `p_mobj.cpp:7495-7498`; `stateprovider.zs:129-140` | the global, through the matrix | same |
| `AttackAngle` and `AttackPitch` | stay the controller’s own: recomputed at `gl_openvr.cpp:2531`, written at `:2533-2537`, and the overwrite runs later, from `:2659` | nothing | follow the line: set at `:160`, overwritten at `:173`, copied at `hw_openxrdevice.cpp:587-590` |
| `AttackPos`, `OffhandPos` and every `Offhand` angle stay honest | `gl_openvr.cpp:2527-2529`, `:2543-2553` | nothing | same: `hw_openxrdevice.cpp:593-609` |
| `WF_TWOHANDSTABILIZED` is set in `WeaponState` at every layer state change, and cleared first when a weapon layer changes state | `p_pspr.cpp:501-515` | the global | same |
| The off-hand weapon gets no ready bits | `weapons.zs:415-418` | the bit | same |
| The off-hand weapon cannot start a shot or an alt shot | `player.zs:393-396`, `:426-429` | the bit | same |
| The off-hand weapon’s buttons are ignored | `p_pspr.cpp:755-758` | the bit | same |
| Every layer whose caller is `player.OffhandWeapon` is skipped, sprite or model | `hw_weapon.cpp:832-835`, `:917-920` | the global | same |
| A second, weaker buzz goes to the other hand on each shot | `p_map.cpp:4771-4774`, `:5700`; `p_mobj.cpp:7557` | the global | same |

The survey says the two angle fields follow the line (`27_VR_LAYER.md` section 7.2). That is true on Quest and not on PC. The source wins, and the kit already knows it (`forge2/kit/hand.zs:38-39`).

Four of the effects test the bit, not the global. Script may write `WeaponState` (`player.zs:3073`), so those four can be passed. The two that read the global itself are the render skip and the main hand’s aim.

### What the grips send on PC

| Control | Main grip not held | Main grip held |
| --- | --- | --- |
| Off grip | key 443, `Pad_RThumb`, latch on or off (`gl_openvr.cpp:2041-2044`) | key 436, `DPadUp`, only with `vr_two_handed_weapons` off. Nothing at all with it on (`gl_openvr.cpp:2091-2094`) |
| Main grip | no key. It is the shift for the other controls while `vr_secondary_button_mappings` is on (`gl_openvr.cpp:1631-1634`). With that off it sends `Pad_LTrigger` (`:1944-1947`) |  |

How script reads them:

- **Keys 443 and 436** arrive in `InputProcess`, and the kit already passes them on (`forge2/kit/extras.zs:282-286`). No grip is a button bit unless he has bound one.
- **A false release:** pressing the main grip while the off grip is held sends key 443 up, because the test includes the shift (`gl_openvr.cpp:2041-2044`).
- **The latch itself** is exact, with no lag, inside a weapon layer’s own action. The engine clears and sets the bit and then calls that action (`p_pspr.cpp:501-515`, `:605`). The kit’s `Tend` runs there.
- **One blind spot:** off grip pressed while the main grip is held, setting on, hands over 50 cm apart. No key, no latch, nothing to read.

Quest sends the same two keys by the same rules (`:442-445`, `:480-483`).

### When two guns trip it by accident

All of these at once: the setting on, a level running, no menu, the controllers under 50 cm apart, and the off grip going down. With a pistol in each hand held in front of the chest the hands are 15 to 35 cm apart, so any squeeze of the off grip does it. Likely causes in his game:

- A Tactical Rig holster or grenade press with the off hand, which is a grip press (`TacticalRig/zscript/rsqtr/rig.zs:840-856`).
- Running, if the off grip is bound to `+speed` as the default preset has it (wadsrc/static/engine/vr/defbind1.txt:10). The preset credited to him leaves that key unbound (defbind3.txt:29).
- A squeeze in excitement.

None of the belt reload’s moves is on that list, because none of them uses the grip.

## Every way round

Three things cannot be done from a pk3, and each has a way round except the last. Everything else works.

| Way | Verdict | The catch |
| --- | --- | --- |
| Draw through it | WORKS WITH A COST | Not through the off hand’s own matrix. Through the main hand’s, with an offset worked out each frame. Models only |
| Fire and reload through it | WORKS | About ten lines in the kit |
| Hold the off gun as something else | WORKS WITH A COST | Costs far more than drawing through it and still does not fix the aim |
| Never let it latch | WORKS WITH A COST | Needs one press from him each session to start |
| Undo the aim change | PC: WORKS WITH A COST. Quest: IMPOSSIBLE | On Quest the hand’s own direction is overwritten in place |
| Use it as the reload signal | WORKS, not worth it | It sticks, it needs the hands close, and a plain grip key is already readable |

### The three walls

1. **Script cannot clear the latch.** Its only writers are `gl_openvr.cpp:1723` and `:1726`. I looked for a third on a new map, on death and on load, and there is none. Clearing the bit does not clear the global, and the next layer state change sets the bit again (`p_pspr.cpp:512-515`).
2. **No layer can be drawn with the off hand’s matrix while latched.** The skip is `caller == player.OffhandWeapon` (`hw_weapon.cpp:917`, sprites `:832`). The choice of hand is the same test (`models.cpp:221`, sprites `hw_weapon.cpp:256`). Whatever passes one fails the other.
3. **On Quest the main hand’s own yaw and pitch are gone while latched.** The wrapper writes them at `VrInputDefault.cpp:160` and overwrites the same array at `:173`. The engine copies it afterwards (`hw_openxrdevice.cpp:587-590`).

For wall 2 I tried three more routes before giving up on it. A layer’s caller is writable (`player.zs:2946`), but a new caller sends the layer to the main hand by the same test. `player.OffhandWeapon` is writable too, with the same result. And the one script call between the skip and the draw, `ModifyBobLayer3D`, is `ui` scope (`weapons.zs:46`) and cannot write either.

### Draw through it: WORKS WITH A COST

The off gun’s layers are given a different caller while latched. They are then drawn with the main hand’s matrix, and the kit moves them to the off hand every frame.

- **Who may own the layer.** An `Inventory` item the player holds. Its layers are not skipped, and the per-tic cull keeps them (`player.zs:559-563`).
- **Which hand draws it.** The main hand, always (`models.cpp:221`).
- **Which object the engine asks for the offsets.** For every layer whose caller is not the ready weapon it asks the class of the weapon on layer `PSP_OFFHANDWEAPON` (`hw_weapon.cpp:328-332`, `:941-964`). That layer still exists while latched, so the off gun itself is asked, once per frame per eye, with the layer’s id.
- **Hand transform.** In that call script can read `AttackPos`, `OffhandPos` and the six angles, which are written each frame before drawing (`gl_openvr.cpp:2525-2553`). The off hand’s turn is `Ry(OffhandAngle) Rx(OffhandPitch) Rz(-OffhandRoll)`, as `gl_openvr.cpp:1313-1316` builds it. The main hand’s drawn turn is the same from its own fields, except latched on PC, where it has to be rebuilt from the two positions.
- **Mirroring.** The engine mirrors whatever the left controller holds (`hw_vrmodes.cpp:464-469`). Script cannot mirror a layer. A second MODELDEF block for the stand-in class with the x scale and the x offset negated gives exactly the engine’s mirror (`models.cpp:245-248`; the winding flips at `:279-281`). One such block per gun serves right- and left-handed play.
- **Depth.** Right. Depth is cleared once and every HUD model is then drawn with depth testing (`hw_drawinfo.cpp:943-951`).
- **Interpolation.** None needed, because the fields are per frame. On PC the two positions are one frame old: `AttackPos` is written at `gl_openvr.cpp:2527` from an offset that is refreshed later in the same frame, at `:1733-1740`.
- **The pivot.** The engine’s second question is called with the wrong arguments (`hw_weapon.cpp:973` against `weapons.zs:48`). The kit already works round it (`forge2/kit/gun.zs:1123-1126`). Stand-in layers answer a pivot of zero.

I checked the routine offline against a copy of the engine’s chain (`gl_openvr.cpp:1273-1324`, `hw_vrmodes.cpp:455-473`, `models.cpp:220-277`): 400 random poses, both handedness, latched and not. The stand-in landed on the off hand’s own layer to within 4e-13 map units.

Catches: models only, since the sprite path offers a 2D bob and nothing else (`hw_weapon.cpp:852-873`). Only this kit’s guns. And the kit reads the bit at tic rate when it draws, so the gun can blink for up to one tic as the latch goes on or off.

A plain world actor moved to the off hand each tic also works, and is worse: 35 times a second, and under every HUD model. The kit’s own note says the same of the avatar’s arms (`forge2/kit/extras.zs:136-140`).

### Fire and reload through it: WORKS

No second actor is needed. The off gun does it itself.

- Its `Tend` already runs every tic while latched, because `A_GunReady` calls it after `A_WeaponReady` (`forge2/kit/gun.zs:877`). So its reload carries on.
- Only the start of a shot is blocked: no ready bits (`weapons.zs:415-418`) and `FireWeapon` returns (`player.zs:393-396`). The gun reads its own trigger bit and starts its own fire state. `A_ReFire` falls through to `Ready`, where the same code catches it (`stateprovider.zs:497-501`).
- The shot still leaves the off hand. The hand is chosen from the weapon (`stateprovider.zs:116-117`, `:129-140`), and the off hand’s angles are never overwritten.

The other route is a layer above every weapon layer that clears the bit last, as BD Reloaded’s gate layers tick first and last (`src/zscript/rsq/flick.zs:16-24`, `:47-48`). It works, by the tick order at `player.zs:551-588`. I do not recommend it: other RSQ mods read that bit to know the aim is taken.

### Hold the off gun as something else: WORKS WITH A COST

With `OffhandWeapon` empty and one main-hand weapon showing both guns, nothing is skipped. What breaks:

- `A_FireProjectile` cannot leave the off hand. It picks the hand from the off-hand weapon (`stateprovider.zs:243-247`), and `FPF_ISOFFHAND` is declared and never read (`constants.zs:327`). `LineAttack` with `LAF_ISOFFHAND` and `SpawnPlayerMissile` with `ALF_ISOFFHAND` still can (`p_map.cpp:4786`, `p_mobj.cpp:7482`).
- The weapon wheel and the holsters, which look for the gun in `OffhandWeapon` through the kit’s service (`forge2/kit/extras.zs:427-456`), and the rule that the other hand keeps what it has (`:398-421`).
- The off gun is then always drawn through the main hand, one frame behind on PC, latched or not.
- The main gun’s aim still swings. This way does nothing for it.

### Never let it latch: WORKS WITH A COST

The setting can be kept off while two guns are out, without saving it, but something he does has to start it each session.

- **The order within a frame does not hold.** The latch is decided at `gl_openvr.cpp:1717-1728`, in the same call that later posts the grip key (`:2041-2044`). A posted key is handled at the top of the next pass of the main loop (`d_main.cpp:1298-1319`). Nothing bound to the grip can beat its own press. The setting must already be off.
- **Play code cannot write it** (`vmnatives.cpp:951-957`). Menu code can only inside an event sent to an open menu (`menu.cpp:277-327`), and an open menu puts the PC on its screen layer and skips the latch block (`gl_openvr.cpp:2343-2351`, `:1704`). So no hidden menu.
- **An alias can.** A KEYCONF alias runs unsafe (`c_dispatch.cpp:831`, `:972-976`). An engine setting it changes is applied and not saved (`c_cvars.cpp:263-276`, `:1587-1590`). `$name` in a command becomes that cvar’s value (`c_commandline.cpp:131`), so `vr_two_handed_weapons $xx_hold` copies a mod cvar that play code may write.
- **It can keep itself going.** `wait` queues the rest of the line (`c_dispatch.cpp:357-385`), the queue runs every game tic (`g_game.cpp:1430`), and an alias may call itself after a `wait` (`c_dispatch.cpp:909-932`). Nothing ever clears that queue: `C_ClearDelayedCommands` has no caller. One start lasts until the game closes.
- **What starts it.** KEYCONF cannot: `wait` is ignored while it is parsed (`c_dispatch.cpp:357`). It has to be a key or a menu row. The least bad is a Controls row that does what his Dual button does and also starts the keeper.
- **Quit, die, save.** On quit the ini gets the last safely set value, which is his own (`c_cvars.cpp:1587-1590`). Death, a save and a new map touch neither the setting nor the queue.

Three traps. It must never switch the setting off while latched, or the latch sticks. If he changes the setting in the VR menu mid-game the keeper would write over it, so script has to notice and adopt his value. And a guess from `c_cvars.cpp:271-276`: on an ini that has never held this line, the saved value could come out empty.

This earns its place on Quest, where the aim cannot be undone. On PC it is a second line of defence.

### Undo the aim change: WORKS WITH A COST on PC, IMPOSSIBLE on Quest

On PC the hand’s own direction is in `AttackAngle` and `AttackPitch` the whole time. Three places in the kit use it while two guns are out and the latch is on:

- **Drawn.** Every main-gun layer goes through the same routine as the stand-in, with the hand’s own turn as the target and no move. Checked offline with it.
- **Measured.** `Axes` in `forge2/kit/hand.zs:48-59` asks `AttackDir`, which is the drawn frame. For hand 0 it returns axes built from the fields instead. Everything the kit measures on a gun goes through `Axes`.
- **Fired.** The engine turns a shot’s angles through `AttackDir` (`stateprovider.zs:129-140`, `p_mobj.cpp:7495`). The kit adds the difference between the two frames to the angles it already passes.

On Quest, wall 3. Roll is honest but is one axis of three. The positions hold no direction. The last honest frame is wrong as soon as the wrist turns.

### Use it as the reload signal: WORKS, not worth it

The latch can be read exactly. But it only starts with the hands under 50 cm apart at the press, it sticks after a menu or a pause, it cannot start while a menu is up, and on Quest it swings the main gun. If a grip signal is ever wanted, key 443 is the better one.

## The recommended reload, gun by gun

The belt is the only one of the four ways that keeps both guns in the hands, uses no button and never brings the hands together. BD Reloaded did not solve this case: with two guns out each reloads itself, and its Dual key gives the hand back for a hand reload (`src/zscript/rsq/dual.zs:6-7`, `src/zscript/rsq/flick.zs:3-7`).

### The four ways compared

| Way | Both guns stay held | Button | Hands under 50 cm | Needs the hips found | Verdict |
| --- | --- | --- | --- | --- | --- |
| Belt | Yes | None | No | Yes | Recommended |
| Tuck | No, one is parked on the body | None if parked by place, the grip with the Rig’s holsters | Yes, while loading | Yes | Works, slow: four hand moves a gun. The kit’s free hand is only ever the off hand (`forge2/kit/gun.zs:196`), so the main hand would need one built |
| Pinch | Yes | None. The grab trigger would fire the gun | Yes, and the controllers knock (`docs/LEARNED_IN_HIS_HANDS.md` item 25) | Yes | Works. It is the belt with a second trip and a knock |
| Gun to gun | Yes | None | Yes | No | The best second choice. No body to guess, but the spare has to be refilled from somewhere, and every gun needs a place to carry it |

The three that bring the hands together are the three that can trip the latch by a stray squeeze.

### Where the hips are

Only the head and two hands are tracked, so the belt is hung on a body that is worked out.

- **With RSQ Tactical Rig loaded,** the belt asks the Rig. Its services give each hip holster’s centre on the map and the body’s heading (`TacticalRig/zscript/rsqtr/hooks.zs:29`, `:270-279`; `body.zs:1014-1024`). Each magazine stands 16 cm in front of its hip’s centre and 5 cm above it. The Rig’s hips default to 18 cm either side and 70 cm under the eyes (`rig.zs:141-153`). His Rig Length, Body Scale, seated places and recentring then move the belt with the holsters, and no new setting is needed.
- **Without the Rig,** the kit keeps its own heading by the Rig’s rules in small: a turn of 10 degrees or more in one tic is a snap turn and carries the belt (BD Reloaded’s number, `flick.zs:72`); a held turn stick carries it; a head held more than 45 degrees off for half a second pulls it round, unless a gun is at the belt. Height is 65 cm under the eyes standing. Under a head height of 1.2 m, read from `HmdPosition` (`hw_vrmodes.cpp:445`), it uses seated places: 30 cm forward, 55 cm down.
- **The one setting:** Belt height, in centimetres. Sideways and forward are forgiven by the catch distance below. Height is what differs between people and chairs.

### How the belt stays clear of everything else

| Other move | What it reads | Why the belt does not set it off |
| --- | --- | --- |
| Flick down | The barrel dropping 45 degrees in four tics (`forge2/kit/gun.zs:174-186`) | The belt is a push with the gun kept level. The kit also forgets the flick while that gun’s well is within 20 cm of its magazine |
| Point down and shoot | The trigger with the barrel 60 degrees down (`gun.zs:697`) | The belt never uses the trigger |
| Sideways throw of an empty magazine | Hand speed across the gun (`tricks.zs:55-61`) | It is the belt’s first move, not a rival |
| Rig holsters and grenades | A grip press inside a place (`rig.zs:840-856`, `:3472`) | The belt acts with no button. The places may overlap in space |
| Rig ammo pouch | The free hand’s grab (`hooks.zs:15`) | With two guns out there is no free hand |

The belt only ever acts on a gun whose magazine is already out, or which is open or short of shells. It cannot start a reload on a loaded gun at rest by the hip.

### Rules that hold for all seven

- **Home is the free-hand reload’s own rule.** A magazine is caught within 11 cm of the well’s line, times Reload Assist, at any tilt, and is home when its top is within 6 cm of the well’s mouth (`gun.zs:495-503`, `:509-511`). Shells go in when any part is within 8 cm of the port (`gun.zs:559-568`).
- **Each gun has its own count and its own step.** One can be half done while the other shoots.
- **A gun with its magazine out still fires the round in its chamber** (`gun.zs:99`).
- **The easy ways finish a half-done reload.** The button or a flick down loads a gun that is standing empty (`gun.zs:486`).
- **A magazine caught and then pulled away goes back to the belt** with its rounds, as one let go by the free hand goes back to the pocket (`gun.zs:128-138`).
- **What stands on the belt is what he carries.** No spare magazine, none shown.

### The seven guns

| Gun | What stands at the hip | What the hand does | Slide, pump or breech with no free hand |
| --- | --- | --- | --- |
| Pistol: box magazine of 14, slide (`examples/vanilla/pistol.py:96-97`) | One magazine, top up | Sweep sideways to throw the empty one out, or muzzle up for one with rounds left. Push the grip down onto the new one | The slide runs home as the gun leaves the belt upward. Lifted slowly, the first trigger pull closes it |
| Chaingun: box of 100 under the body (`chaingun.py:144`) | One box, top up | The same. Its design puts the well under the body, so the gun stays level | If its model has a charging part, it runs home as the slide does. If not, it feeds when the box is home (`gun.zs:625`) |
| Plasma rifle: cell of 40 (`plasma.py:211`) | One cell, top up | The same | No part to work |
| Pump shotgun: tube of 7 through a port (`shotgun.py:132-133`) | A row of shells, heads up | Touch the port to the row. Each touch puts in as many as his shells setting. Lift off 10 cm and touch again for more | The pump is snapped down and up with one hand, or tossed. The kit already does both when both hands hold guns (`gun.zs:251-276`, `:279`) |
| Super shotgun: breaks open, 2 shells (`ssg.py:107-108`) | Two shells side by side | Snap down to open, and the empties fly out. Bring the open breech to the two shells. Snap up to shut | The snap open and shut exists (`gun.zs:385-389`) but only runs with a free hand. It is let through for two guns |
| Rocket launcher: drum of 5 from behind (`rocket.py:155`) | Rockets, nose up | Bring the back of the launcher down onto a rocket. One a touch | No part to work. The drum turns itself |
| BFG: the plasma rifle’s cell, two shots (`bfg_new.py:43`) | One cell | As the plasma rifle | No part to work |

The rocket launcher and the BFG reload only when he switches that on for them (`rocket_new.py:24`, `bfg_new.py:43`). Until then they shoot from what he carries and the belt shows nothing for them.

### The other three ways, where a gun makes a difference

| Gun | Tuck | Pinch | Gun to gun |
| --- | --- | --- | --- |
| Pistol | Today’s free-hand reload, once the other pistol is parked | A magazine under the other pistol, carried across | The best fit: a spare on each pistol, and one pistol’s frame pushes the other’s slide |
| Chaingun, plasma rifle | A long gun parked under the arm has to be drawn there and found again | A 100-round box does not sit in two fingers | No sensible place for the other gun’s box |
| Pump shotgun | The freed hand can work the pump properly, which is the one real gain | Shells pinch well | The other gun’s body can push the pump |
| Super shotgun | Two shells in the freed hand, as now | Two shells pinch well | Nothing gained |
| Rocket launcher, BFG | Works as the free-hand reload | A rocket or a cell is too big to pinch | Nothing gained |

## How to build it in the kit

Six steps, smallest useful piece first. Steps 1 to 3 are the reload. Steps 4 to 6 make a tripped latch harmless. Every sketch is ZScript in the kit’s own style and has not been compiled. Line numbers are in `forge2/kit/` as it stands.

### What changes, and where

| Step | File and function | Change |
| --- | --- | --- |
| 1 | `gun.zs` `A_GunReady` (877) | The other hand’s gun starts its own shot while the hold is on |
| 2 | `extras.zs` `@P@_Game`: new `Slot`, `BeltTick`; `InputProcess` (282-286); `WorldTick` (364-422) | Where the two magazines stand. The turn stick’s keys are passed on like the grip’s |
| 2 | `gun.zs` `Tend` (189-342), new `Belted`; `A_Shoot` (691-771); `DippedDown` (175-186) | The magazine path at the belt. The slide on the lift or the first pull. No flick read at the belt |
| 3 | `gun.zs` `LoadShells` (531-587), `LoadBreech` (409-443), `Hinge` (369-401) | Shells from the belt. The snap open and shut let through for two guns |
| 4 | `tricks.zs` `Fool` (29-125) | Muzzle up lets a magazine with rounds in it go. Optional |
| 5 | `hand.zs` `@P@_At`: new `Turned`, `Mul`, `Through`, `DrawnMain`, `Line` | The drawing routine |
| 5 | `gun.zs` `Layer` (880-900), `Wear` (901-908), `ModifyBobLayer3D` (1137-1167), `ModifyBobPivotLayer3D` (1230-1241) | The stand-in owns the other gun’s layers while the hold is on |
| 5 | `forge2/gun.py:869` | A second MODELDEF block per gun, for the stand-in |
| 6 | `hand.zs` `Axes` (48-59); `gun.zs` `A_Shoot`, `ModifyBobLayer3D` | PC only: the main gun measured, drawn and fired on its own aim |

Nothing changes in `twin.zs`, `one.zs`, `parts.zs` or the free hand. The other hand’s gun carries no attachments (`parts.zs:25`), so they need no stand-in.

**New actors:** one, `@P@_Shade`, an `Inventory` item that owns the stand-in layers. The belt’s magazines are the kit’s own dropped-magazine actors.

**New layers:** one, the stand-in’s gun body, id 2326 (2356 for the other hand). Ids 2325 to 2329 are unused (`gun.zs:11-13`, `extras.zs:42`, `parts.zs:9`).

**New settings:** two rows. Belt reload, on. Belt height, in centimetres, 0. Where they go on the page is his to say.

### Step 1: the other hand’s gun fires through the hold

This is the whole of it. It replaces what `FireWeapon` would have done (`player.zs:398-415`) for the one case the engine refuses.

```
action void A_GunReady()
{
	A_WeaponReady(WRF_ALLOWRELOAD);
	if (invoker.ThroughHold(PlayerPawn(self))) return;    // it is in its Fire state now, and that state tends it
	A_Tend();
}
// THE ENGINE'S TWO-HANDED HOLD IS ON AND THIS IS THE OTHER HAND'S GUN. The engine gave it no ready bits (weapons.zs 415) and
// FireWeapon will refuse it (player.zs 393). So it starts its own shot. The bit is exact here: the engine set it just
// before calling this state (p_pspr.cpp 501-515).
bool wasFire2, wasAlt2;
bool ThroughHold(PlayerPawn p)
{
	let pl = p.player;
	int b = pl.cmd.buttons;
	bool f = b & BT_OFFHANDATTACK, a = b & BT_OFFHANDALTATTACK, go = false;
	if (side && pl.OffhandWeapon == self && (pl.WeaponState & WF_TWOHANDSTABILIZED) && pl.PendingWeapon == WP_NOCHANGE && p.health > 0)
	{
		State st = null;
		if (f && (!wasFire2 || !bNoAutofire) && CheckAmmo(PrimaryFire, true)) { bAltFire = false; st = GetAtkState(!!pl.refire); }
		else if (a && (!wasAlt2 || !bNoAutofire) && FindState('AltFire') && CheckAmmo(AltFire, true)) { bAltFire = true; st = GetAltAtkState(!!pl.refire); }
		if (st)
		{
			pl.WeaponState &= ~WF_OFFHANDBOBBING;
			p.PlayAttacking();
			pl.SetPsprite(PSP_OFFHANDWEAPON, st);
			if (!bNoAlert) p.SoundAlert(p, false);
			go = true;
		}
	}
	wasFire2 = f; wasAlt2 = a;
	return go;
}
```

The reload needs nothing: `Tend` reads the reload button itself (`gun.zs:202`) and already runs every tic.

### Step 2: the belt, for every gun with a magazine

The pistol, the chaingun, the plasma rifle and the BFG all load through `LoadMagazine`, so one path serves the four.

**Where the magazines stand.** With the Rig loaded its services answer. Without it the kit keeps its own heading.

```
extend class @P@_Game
{
	double beltYaw[MAXPLAYERS], beltWas[MAXPLAYERS]; int beltOff[MAXPLAYERS]; bool beltSet[MAXPLAYERS], stick[MAXPLAYERS];
	const BELT_F = 0.16; const BELT_UP = 0.05;          // metres: in front of the hip's centre, and above it
	// the top of the magazine for that hand's gun, on the map. false: no belt this tic
	static Vector3, bool Slot(PlayerPawn p, int side)
	{
		double upm = @P@_At.F('vr_vunits_per_meter', 34), ps = @P@_At.PS(), lift = @P@_At.OptF(p, "belt_up", 0) * 0.01;
		bool left = (side == 1) != @P@_At.LeftHanded();   // the other hand is the left one for a right-handed player
		let rs = Service.Find("RSQTR_RigService"); let bs = Service.Find("RSQTR_BodyService");
		if (rs && bs)
		{
			int r = left ? 0 : 1;                           // the Rig's Left hip, Right hip (rig.zs, RSQTR_Region.NAMES)
			double x = rs.GetDouble("region.x", "", r, 0, p), yaw = bs.GetDouble("body.yaw", "", 0, 0, p);
			if (x < 1e8 && yaw < 900)                       // (1e9 and 999 are its "I do not know")
				return (x + cos(yaw) * BELT_F * upm, rs.GetDouble("region.y", "", r, 0, p) + sin(yaw) * BELT_F * upm,
					rs.GetDouble("region.z", "", r, 0, p) + (BELT_UP + lift) * upm / ps), true;
		}
		let g = @P@_Game(EventHandler.Find("@P@_Game")); int i = p.PlayerNumber();
		if (!g || !g.beltSet[i]) return (0, 0, 0), false;
		bool sits = p.HmdPosition.y + @P@_At.F('vr_height_adjust', 0) < 1.2;     // the head's height in the room, metres
		double f = sits ? 0.30 : 0.16, l = (left ? 0.20 : -0.20) * (sits ? 0.6 : 1), u = (sits ? -0.55 : -0.65) + lift, yaw = g.beltYaw[i];
		Vector2 at = p.pos.xy + (cos(yaw) * f - sin(yaw) * l, sin(yaw) * f + cos(yaw) * l) * upm;
		return (at.x, at.y, p.player.viewz + u * upm / ps), true;
	}
	// the kit's own heading for the body (WorldTick, once a tic a player; atBelt: one of his guns is at its magazine)
	void BeltTick(PlayerPawn p, int i, bool atBelt)
	{
		double d = Actor.deltaangle(beltWas[i], p.angle);
		if (!beltSet[i]) { beltYaw[i] = p.angle; beltSet[i] = true; }
		else if (abs(d) >= 10 || stick[i]) beltYaw[i] += d;                 // a snap turn, or the turn stick held: the room turned
		double lead = Actor.deltaangle(beltYaw[i], p.angle);
		beltOff[i] = abs(lead) > 45 && !atBelt ? beltOff[i] + 1 : 0;        // a head held far round: he has turned in the room
		if (beltOff[i] > 17) beltYaw[i] += clamp(lead, -6, 6);
		beltWas[i] = p.angle;
	}
}
```

`stick` is set from keys `Axis3Plus` and `Axis3Minus` in `InputProcess`, sent on as the grip is. The PC sends those keys for the turn stick (`gl_openvr.cpp:2198-2206`), and the Rig reads them for the same reason (`rig.zs:859-863`).

**The magazine path.** It is `LoadMagazine`’s catch and seat with the roles turned round: the magazine stands still and the gun comes to it. In `Tend`, before the loaders:

```
// two guns: nobody has a hand for it, and the magazine stands on the belt
bool two = !fh && how == 0 && @P@_Gun(side ? p.player.ReadyWeapon : p.player.OffhandWeapon) && @P@_At.Good(p, side) && @P@_At.Opt(p, "belt", 1);
Vector3 top; bool there = false;
if (two) { Vector3 w; [w, there] = @P@_Game.Slot(p, side); top = InMe(p, w); }
...
else if (loading == MAGAZINE) { if (!(two && there && Belted(p, top))) LoadMagazine(p, byHand, press, relPress, off, hand); }
```

```
bool atBelt;
bool Belted(PlayerPawn p, Vector3 top)        // true: the belt has this gun this tic
{
	Vector3 d = top - wellAt; double deep = Up(d); Vector3 beside = d + magWay * deep;
	double cap = REACH * assist, mouth = (wellAt - magTopAt) dot magWay, out = (top - magTopAt) dot magWay;
	bool near = beside.Length() < cap && deep < mouth + cap * 0.5 && deep > -cap;       // LoadMagazine's own catch (gun.zs 495-497)
	if (near) pitN = 0;                                                                 // no flick down is read off a gun at its belt
	bool waits = phase == EMPTY || (phase == BYSELF && !magIn && clock > 4 && clock < 24);   // (his own hand is quicker: gun.zs 516)
	if (waits && near && Any())
	{
		int n = Take(clipSize);
		if (n <= 0) return false;
		phase = INSERT; magIn = true; rounds = n; atBelt = true; magOut = magWas = out;
		@P@_At.Buzz(p, side, 0.4, 2);
		return true;
	}
	if (phase != INSERT || !atBelt) return false;
	magOut = out;
	if (out < mouth + MOUTH * assist) { slideIn = slideWas = min(1.6, out / 7); atBelt = false; Home(p); }      // home as soon as it is at the mouth (gun.zs 509-511)
	else if (out > mouth + cap * LEAVE_MUL || beside.Length() > cap * LEAVE_MUL) { GiveBack(rounds); rounds = 0; magIn = false; magOut = 0; atBelt = false; phase = EMPTY; }
	return true;
}
```

`Home` buzzes both hands (`gun.zs:627`). At the belt it should buzz only the hand that holds the gun.

**What is seen.** While the gun stands empty, the magazine on the belt is the gun’s own dropped-magazine actor (`magKind`, `one.zs:86`), moved to `Slot` each tic and showing the frame for a full one. From the catch on, the belt’s copy is hidden and the gun’s own `PartMag` layer shows it on the well’s line, where `Placed` already draws a magazine that is part way in (`gun.zs:1181-1186`). So the magazine at the belt can be the model that ends up in the gun, and what goes in is seen going in. Step 5’s routine can later draw the belt’s copy as a layer too, at headset rate.

**The slide.** A slide that stayed open on a full magazine runs home on an upward move of the hand, or on the first pull, which is then not a shot. It is the same release alt fire already does (`gun.zs:830-834`).

```
// in Tend, two guns out: the gun comes up off the belt and the slide runs home
if (two && locked && magIn && rounds > 0 && phase == IDLE && mainGo.z > SNAP_CM) { locked = false; Feed1(); Say(p, "close"); @P@_At.Buzz(p, side, 0.6, 2); }

// in A_Shoot, before the dry click: lifted too slowly, the pull closes it and is held over
if (w.locked && w.magIn && w.rounds > 0 && w.phase == IDLE && !@P@_FreeHand(player.OffhandWeapon))
{
	w.locked = false; w.Feed1(); w.heldOver = true;
	w.Say(p, "close"); @P@_At.Buzz(p, invoker.side, 0.6, 2);
	player.SetPsprite(invoker.Psp(), w.FindState("DryHold"));
	return;
}
```

### Step 3: shells and the breech

`LoadShells` and `LoadBreech` take ammo into the free hand first and then test how near it is to the port (`gun.zs:550-568`, `:415-427`). At the belt there is no carrying step.

- **Pump shotgun and rocket launcher.** With `two` and the gun short of shells, measure from `top` to `wellAt` with the test `LoadShells` already uses. Under `PORT_NEAR * assist` and armed: take and add as many as the shells setting, and disarm. Over `PORT_AWAY * assist`: arm again. This is lines 559 to 568 with `Take` in place of what the hand held.
- **Super shotgun.** The same against `Swung(wellAt)`, only while open (`gun.zs:423-427`).
- **The snaps.** `Hinge` reads the snap down and up only inside `byHand` (`gun.zs:383-389`). Make that `byHand || two`.
- **The pump** needs nothing. With a gun in each hand it is already flicked (`gun.zs:279`).

### Step 4: muzzle up, optional

The sideways throw only takes an empty magazine (`tricks.zs:56`). For one with rounds left: two guns out, the barrel 60 degrees or more above level, the trigger up, no shot for 20 tics, held for 8 tics. Then `phase = DROP`, exactly as the throw does at line 58. The kit’s `Pitch` gives the angle (`hand.zs:61`). The magazine keeps its rounds on the floor if he has that on (`gun.zs:649`).

It must not use a wrist snap. His own note on the old reload flick is that it hurt (`RSQ_BrutalDoom_Reloaded/src/zscript/rsq/flick.zs:10-11`).

### Step 5: the stand-in, so the other gun stays visible

**The routine.** It answers one question: where must a layer drawn by the main hand be put, to land where another pose would have drawn it? This is the code I checked offline, in the kit’s style.

```
extend class @P@_At
{
	// rows of Ry(a) Rx(b) Rz(c): the order the engine turns a hand and a layer in (gl_openvr.cpp 1297-1300, models.cpp 259-261)
	static clearscope Vector3, Vector3, Vector3 Turned(double a, double b, double c)
	{
		double sa = sin(a), ca = cos(a), sb = sin(b), cb = cos(b), sc = sin(c), cc = cos(c);
		return (ca * cc + sa * sb * sc, -ca * sc + sa * sb * cc, sa * cb), (cb * sc, cb * cc, -sb), (-sa * cc + ca * sb * sc, sa * sc + ca * sb * cc, ca * cb);
	}
	static clearscope Vector3 Ap(Vector3 r1, Vector3 r2, Vector3 r3, Vector3 v) { return (r1 dot v, r2 dot v, r3 dot v); }
	static clearscope Vector3 TAp(Vector3 r1, Vector3 r2, Vector3 r3, Vector3 v) { return r1 * v.x + r2 * v.y + r3 * v.z; }
	static clearscope Vector3, Vector3, Vector3 Mul(Vector3 a1, Vector3 a2, Vector3 a3, Vector3 b1, Vector3 b2, Vector3 b3)
	{
		Vector3 c1 = (b1.x, b2.x, b3.x), c2 = (b1.y, b2.y, b3.y), c3 = (b1.z, b2.z, b3.z);
		return (a1 dot c1, a1 dot c2, a1 dot c3), (a2 dot c1, a2 dot c2, a2 dot c3), (a3 dot c1, a3 dot c2, a3 dot c3);
	}
	// from the main hand to the other, metres, in the frame the hands turn in (x, up, z)
	static clearscope Vector3 Line(PlayerPawn p) { Vector3 d = p.OffhandPos - p.AttackPos; return (d.x, d.z * PS(), -d.y) / F('vr_vunits_per_meter', 34); }
	// THE MAIN HAND'S TURN AS IT IS DRAWN THIS FRAME. Held in two hands on a PC the gun is drawn along the line between the hands
	// while the fields stay the controller's own (gl_openvr.cpp 1742-1753 against 2531-2537). On Quest the fields are the line already.
	static clearscope Vector3, Vector3, Vector3 DrawnMain(PlayerPawn p)
	{
		Vector3 a, b, c;
		if (!(p.player.WeaponState & WF_TWOHANDSTABILIZED) || F('vr_mode', 0) != 10) [a, b, c] = Turned(p.AttackAngle, p.AttackPitch, -p.AttackRoll);
		else { Vector3 d = Line(p); [a, b, c] = Turned(atan2(-d.x, -d.z), atan2(d.y, (d.x, d.z).Length()), -p.AttackRoll); }
		return a, b, c;
	}
	// t, r, p: what the kit answers for the layer (move, turn, pivot).  m: the main hand's turn as drawn.  o: the other pose's turn.
	// d: from the main hand to that pose (Line).  L, g: the model's own chain after the hand, a scale an axis and a move (below).
	// Answers a move and a turn, for a pivot of (0, 0, 0).
	static clearscope Vector3, Vector3 Through(Vector3 t, Vector3 r, Vector3 p, Vector3 m1, Vector3 m2, Vector3 m3, Vector3 o1, Vector3 o2, Vector3 o3, Vector3 d, Vector3 L, Vector3 g)
	{
		Vector3 q1, q2, q3; [q1, q2, q3] = Mul((m1.x, m2.x, m3.x), (m1.y, m2.y, m3.y), (m1.z, m2.z, m3.z), o1, o2, o3);     // the other pose, seen from the hand that draws
		Vector3 tq = TAp(m1, m2, m3, d);
		Vector3 c1 = (q1.x, q1.y * L.y / L.x, q1.z * L.z / L.x), c2 = (q2.x * L.x / L.y, q2.y, q2.z * L.z / L.y), c3 = (q3.x * L.x / L.z, q3.y * L.y / L.z, q3.z);
		Vector3 tc = Ap(q1, q2, q3, g) + tq - g; tc = (tc.x / L.x, tc.y / L.y, tc.z / L.z);
		Vector3 b1, b2, b3; [b1, b2, b3] = Turned(r.x, r.y, r.z);
		Vector3 n1, n2, n3; [n1, n2, n3] = Mul(c1, c2, c3, b1, b2, b3);
		Vector3 w = Ap(c1, c2, c3, Ap(b1, b2, b3, t - p) + p) + tc;
		return TAp(n1, n2, n3, w), (atan2(n1.z, n3.z), -asin(clamp(n2.z, -1, 1)), atan2(n2.x, n2.y));
	}
}
```

`L` and `g` come from the gun’s own MODELDEF numbers, which the generator knows, and the player’s three `vr_3dweaponOffset` settings. They are `models.cpp:225-251` written out. `mir` is -1 when the engine mirrors the hand whose chain it is, which is the left controller.

```
L = (mir * 0.01 * scaleX, 0.01 * scaleZ, 0.01 * scaleY);
g = (mir * 0.01 * (offsetX - scaleX * vrX), 0.01 * (5 + offsetZ + scaleZ * vrY), 0.01 * (30 + offsetY + scaleY * vrZ));
```

**The stand-in owns the layers.** While the hold is on, the other hand’s gun passes `@P@_Shade` as the owner in every `Layer` call. `Layer` already takes an owner (`gun.zs:880`). The engine then draws those layers with the main hand and still asks this gun where they go.

```
class @P@_Shade : Inventory
{
	Default { Inventory.MaxAmount 1; +INVENTORY.UNDROPPABLE +INVENTORY.UNTOSSABLE }
	States { Spawn: TNT1 A -1; Stop; Show: TNT1 A -1; Stop; }
}

// in Layer: the stand-in has one state and wears the gun's own sprite and frame
bool shade = by is "@P@_Shade";
...
ps.SetState(shade ? by.FindState("Show") : by.FindState(st));
...
if (shade) { State s = FindState(st); ps.Sprite = s.sprite; ps.Frame = frame >= 0 ? frame : s.Frame; }
```

The gun’s own body is the one layer that cannot change owner: layer `PSP_OFFHANDWEAPON` must belong to the off-hand weapon or the engine destroys it (`player.zs:563`). So the body gets one stand-in layer of its own, 2326, shown only while the hold is on.

```
// at the end of ModifyBobLayer3D, for a layer the stand-in owns
if (held2)
{
	let p = PlayerPawn(owner);
	Vector3 m1, m2, m3, o1, o2, o3;
	[m1, m2, m3] = @P@_At.DrawnMain(p);
	[o1, o2, o3] = @P@_At.Turned(p.OffhandAngle, p.OffhandPitch, -p.OffhandRoll);
	[t, r] = @P@_At.Through(t, r, PivotNow(layer, f), m1, m2, m3, o1, o2, o3, @P@_At.Line(p), chainL, chainG);
	noPivot = true;                      // ModifyBobPivotLayer3D answers (0, 0, 0) for this one
}
```

**The generator.** `gun.py:869` writes one MODELDEF block per gun. It writes each again for `@P@_Shade`, with the first number of `Scale` and the first number of `Offset` negated. MODELDEF is looked up by the caller’s class (`hw_weapon.cpp:922`), so without this block the stand-in draws nothing.

### Step 6: the main gun on its own aim, PC only

With two guns out, the hold on and `vr_mode` 10:

- **Drawn.** The main gun’s own answers in `ModifyBobLayer3D` go through `Through` with `o` as `Turned(AttackAngle, AttackPitch, -AttackRoll)` and `d` as zero.
- **Measured.** `Axes` for hand 0 builds its three axes from the same fields instead of asking `AttackDir`. Then the belt, the casings and the flash all sit where the gun is drawn.
- **Fired.** The two angles below are added to what `A_Shoot` passes to `A_FireBullets` and `A_FireProjectile` (`gun.zs:744`, `:751`).

```
// how far the drawn frame is from the hand's own, as the two angles a shot is given
play Vector2 OwnAim(PlayerPawn p)
{
	double a = p.AttackAngle + 90, e = p.AttackPitch;                       // the hand's own aim: yaw, and degrees up
	Vector3 h = (cos(e) * cos(a), cos(e) * sin(a), sin(e));
	Vector3 f = @P@_At.Dir(p, 0, 0, 0), l = @P@_At.Dir(p, 0, 90, 0), u = @P@_At.Dir(p, 0, 0, 90);   // the drawn frame, from AttackDir
	return (atan2(h dot l, h dot f), asin(clamp(h dot u, -1, 1)));
}
```

Through the hand’s matrix a positive pitch offset is up, not down (`hw_vrmodes.cpp:406-411`), which is why the kit’s own `Dir(p, hand, 0, 90)` is its up axis (`hand.zs:58`). The kit’s exact-shot printout (`gun.zs:745-757`) will show at once if a sign here is wrong.

### Not in the six steps: the keeper, for Quest

If the main gun’s swing on Quest ever matters enough, the alias route from the section above is three KEYCONF lines and one Controls row. It is not needed on PC once step 6 is in.

```
alias @p@_keep "vr_two_handed_weapons $@p@_hold; wait 2; @p@_keep"
alias +@p@_dual "+user3; @p@_keep_once"
alias -@p@_dual "-user3"
```

`@p@_hold` is a mod cvar that play code sets: off while two guns are out and the latch is not set, his own value otherwise. `@p@_keep_once` has to start `@p@_keep` only the first time, and how best to do that is not settled. An alias may be named with a leading `+` sign. The alias command puts no test on the name (c\_dispatch.cpp:813-832), and a key bound to it runs the matching minus name on release (c\_bind.cpp:897-910).

## What only his hands can settle

Five tries, each under a minute. The first, second and fourth can be done on the build he has now.

1. **The accident as it is today.** Two pistols out, hands together, squeeze and hold the left grip. The left pistol should vanish and the right one swing to point at the left hand. Fire the right one: the shots should go along that line. If the right pistol does not swing, my reading of `gl_openvr.cpp:1742-1755` is wrong for his setup and step 6 is not needed. This also shows which control his controllers report as the grip.
2. **The stuck latch.** Squeeze as above, keep holding, open the menu, let go with the menu open, close it. The left pistol should stay gone until he squeezes and lets go again. If it comes back by itself, the stuck case does not happen on his PC.
3. **Where the belt is.** With the Rig on, stand as he plays and drop both pistols to where his hands want a belt to be. Look down. Are the grips a hand’s width in front of the hip holsters and a little above them? Then the same sitting. The answer sets the two numbers in `Slot`, or says the slider is enough.
4. **The sweep.** Empty both pistols and throw the magazines out sideways, both hands at once, ten times. Does it come off every time without thought? If not, an empty magazine should also fall by itself as the gun reaches the belt.
5. **Muzzle up.** In a real fight, does a pistol ever point steeply up for a quarter of a second without firing: at something overhead, or resting on a shoulder? If it does, the angle goes to 75 degrees or step 4 is left out.

## The last page: a wish for REMA

This page needs an engine change. It is a separate wish for UZDXREMA and no part of the stock answer above.

One small change would make two guns never latch at all: let the weapon say no. In REMA’s copy of the latch block (`gl_openvr.cpp:1717-1728` here, and its OpenXR twin), before the latch is set, ask the play side. The simplest form is a script virtual on `PlayerPawn`, `CanStabilise()`, which answers true by default. A set answers false while the other hand holds a real gun. About ten lines of C++.

With that, steps 5 and 6 and the keeper are not needed on REMA. The belt reload itself is the same script on both engines.

Four more, in the order I would want them:

| Wish | Where | What it buys |
| --- | --- | --- |
| Clear the latch when it cannot be let go: a menu opens, the game pauses, the setting goes off, a new map starts | beside `gl_openvr.cpp:1704` | The stuck latch is gone for every mod |
| A hand for each layer: a field on the layer, read where the hand is chosen and where the skip is made | `models.cpp:221`, `hw_weapon.cpp:256`, `:832`, `:917` | Any actor’s layer in either hand. No stand-ins, and the avatar’s arms sit on the right hand for free |
| The controller’s own angles always in the fields, on both builds, and the drawn aim in two new ones | `gl_openvr.cpp:2531-2537`, `hw_openxrdevice.cpp:587-590` | Script never has to rebuild one from the other, and Quest gets what PC has |
| The grips as buttons in the ticcmd | `gl_openvr.cpp:2041-2044`, `:2091-2094` | A grip can be read with the main grip held, and in a netgame |

And one fix found on the way: `hw_weapon.cpp:973` calls `ModifyBobPivotLayer3D` with the pivot’s three numbers in front of the layer and the fraction, which the script side does not declare (`weapons.zs:48`). The kit works round it today.
