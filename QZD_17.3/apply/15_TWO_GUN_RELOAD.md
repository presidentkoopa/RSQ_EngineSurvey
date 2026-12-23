# Two-gun hand reload on stock QuestZDoom 17.3

2026-12-23, revised the same day. Answers `Forge2/docs/PROMPT_TWO_GUN_RELOAD.md`. Read from source at tag `qzd17.3` (engine 9afc7509, Quest wrapper acb37cd3) and Forge2 `b332159`. Nothing was run in the game; no sketch here has been compiled.

## Page one

Two guns can both be reloaded by hand on stock QuestZDoom 17.3, with no engine change. The hand that holds the other gun does the work, with its gun still in it: it pulls the magazine, takes a new one from the belt, pushes it up the well and racks the slide.

The kit already has every one of those moves, for one gun and a free hand. With two guns out it refuses them all for one reason: it counts the other hand as a hand only when that hand is empty (`forge2/kit/gun.zs:199`, `:213`). Lifting that is the job. The engine does not stand in the way of it.

Nothing here was run. Every engine claim comes from reading the source at tag `qzd17.3`, and the kit and BD Reloaded claims from reading their code. The kit was being changed while this was written, so its line numbers are pinned: they are Forge2 at commit `b332159`.

### What it feels like with two pistols

The right pistol has run dry and its slide stays back.

1. **Magazine out.** Bring the left hand under the right pistol’s grip and close it. Closing is his Grab control: the trigger, unless he changed it. Pull down and the magazine comes out in the hand. Let go and it drops. Or sweep the right hand sideways and the empty one flies out, as it does today.
2. **New magazine.** Drop the left hand to its own hip and close it. A fresh magazine is in the hand. The left pistol swings down and hangs from the trigger finger.
3. **Magazine in.** Bring it under the right pistol and push up. It is caught on the well’s line and goes home about 6 cm short, as his free-hand reload does now. Both hands buzz. Open the hand and the left pistol swings back up into the grip.
4. **Slide.** Put the left hand on the right pistol’s slide, close it, pull back, let go. The slide runs home and feeds a round.

Then the same with the hands swapped, for the left pistol.

Each of the four is the code that runs today for one gun and a free hand (`gun.zs:478-487`, `:490-493`, `:501-520`, `:289-324`). None of the moves is new.

### The one new rule: when a trigger is a hand

With a gun in the working hand, the trigger is both that gun’s shot and the hand’s grab. So it takes hold only where there is something to take hold of:

- under the other gun’s magazine;
- at its own hip, while the other gun is waiting for ammunition;
- on the slide or handle of a gun that is waiting to be racked;
- on the barrels of a break-open gun that has fired or stands open.

Anywhere else it shoots. Two pistols held side by side keep firing, because beside the other gun is none of those places. A pump needs no trigger at all: a hand on a pump that is due works it, as now.

### What it costs

- **One gun at a time.** Each hand is the other gun’s helper, so both cannot be loaded by hand in the same moment. Both at once stays with the reload button.
- **A working hand cannot shoot** its own gun until it lets go. The gun being loaded still fires the round in its chamber.
- **The picture is plain in the first version.** The working fist stays closed, its gun hangs from the finger, and the magazine is seen in the fist. A posed hand is art for later.
- **One change in the generator,** so that a gun’s hand can show any gun’s magazine.
- **Local only.** It stays in step in a netgame no better than the one-gun reload does today, which measures the hands on the local machine (`forge2/kit/hand.zs:65-71`).

### The easy ways stay

The stock reload button still loads both guns. A flick down, or pointing down with the trigger, still loads that hand’s gun. One gun with a free hand is not touched.

### The engine’s two-handed hold

The hold starts when the off hand’s grip is pressed with the controllers under 50 cm apart (`gl_openvr.cpp:1717-1728`). The reload uses the trigger, so it does not start the hold itself. But the hands are inside 50 cm for the whole reload, so one stray squeeze starts it in the middle.

When that happens with two guns out today, the left gun vanishes and stops firing, and the right gun swings to point at the left hand and shoots along that line. It ends when he lets go of the grip.

Three fixes in the kit make that harmless:

1. The left gun keeps firing. About ten lines.
2. The left gun stays visible. It is drawn through the right hand instead, placed at the left hand every frame.
3. On a PC, the right gun keeps its own aim, drawn and fired. On Quest this one cannot be done: the engine overwrites the only copy of the hand’s own direction there.

### What I am not sure of

- Nothing was compiled. The moves are existing code. The trigger rule and the hanging gun are sketches.
- Whether a gun hanging from the finger is the picture he wants. The build section has the other choice. The moves are the same either way.
- Where his hand goes for its hip. One try settles it.
- The drawing maths for fix 2 was checked offline against a copy of the engine’s matrix chain, not in the headset.
- Which control SteamVR reports as the grip on his controllers. A source comment says the Index A button shares the grip’s id (`gl_openvr.cpp:1584`).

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

The hand reload adds one more: the hands are together for all of it. With Grab left on the trigger it presses no grip itself.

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
- **The pivot.** The engine’s second question is called with the wrong arguments (`hw_weapon.cpp:973` against `weapons.zs:48`). The kit already works round it (`forge2/kit/gun.zs:1132-1135`). Stand-in layers answer a pivot of zero.

I checked the routine offline against a copy of the engine’s chain (`gl_openvr.cpp:1273-1324`, `hw_vrmodes.cpp:455-473`, `models.cpp:220-277`): 400 random poses, both handedness, latched and not. The stand-in landed on the off hand’s own layer to within 4e-13 map units.

Catches: models only, since the sprite path offers a 2D bob and nothing else (`hw_weapon.cpp:852-873`). Only this kit’s guns. And the kit reads the bit at tic rate when it draws, so the gun can blink for up to one tic as the latch goes on or off.

A plain world actor moved to the off hand each tic also works, and is worse: 35 times a second, and under every HUD model. The kit’s own note says the same of the avatar’s arms (`forge2/kit/extras.zs:136-140`).

### Fire and reload through it: WORKS

No second actor is needed. The off gun does it itself.

- Its `Tend` already runs every tic while latched, because `A_GunReady` calls it after `A_WeaponReady` (`forge2/kit/gun.zs:886`). So its reload carries on.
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

The other hand does every part of the reload with its own gun still in it. This is the kit’s reload for one gun and a free hand, let through for two guns, with one rule added for the trigger.

BD Reloaded did not solve this case: with two guns out each reloads itself, and its Dual key gives the hand back for a hand reload (`src/zscript/rsq/dual.zs:6-7`, `src/zscript/rsq/flick.zs:3-7`).

### The ways compared

| Way | Is it reloading by hand | Both guns stay held | Verdict |
| --- | --- | --- | --- |
| The other hand works, gun in it | Yes. Magazine, slide, handle, pump and breech are each taken hold of and moved | Yes. The working hand’s gun hangs from its trigger finger | Recommended |
| Tuck: park one gun on the body and reload with the freed hand | Yes | No | Works. It is BD Reloaded’s answer with a place instead of a key. Two more moves a gun, and the main hand needs a free hand built for it: the kit’s free hand is only ever the off hand (`gun.zs:199`) |
| Gun against gun: no grab, one gun’s body pushes the other’s slide or pump | Partly. Nothing is taken hold of, so no magazine can be carried | Yes | The pump already works this way (`gun.zs:255-262`). Not enough alone |
| Belt push: the gun is pushed onto a magazine that stands at the hip | No. It is a gesture with a place, as the flick down is a gesture | Yes | Not recommended |

### When a trigger is a hand

With a gun in the working hand, its trigger takes hold only in these cases. `GRAB` is 10 cm and `GRAB_PUMP` 11 cm (`gun.zs:18`), both times Reload Assist.

| Where the working hand is | The other gun must be | The trigger then |
| --- | --- | --- |
| Below the base of its magazine, within `GRAB` | at rest with a magazine in it | takes the magazine |
| At the hand’s own hip, within 14 cm times Reload Assist | without a magazine, short of shells, or broken open and short | takes a magazine or shells |
| On its slide or charging handle, within `GRAB` | holding rounds with none in the chamber | takes the slide |
| On its barrels, within `GRAB_PUMP` | a break-open gun that has fired or stands open | takes the barrels |
| Anywhere, with something already in the hand | any | keeps hold until let go |
| Anywhere else | any | fires its own gun |

The rule is narrow on purpose. With a free hand the trigger has nothing else to do, so the kit is generous: a magazine is taken anywhere away from the gun unless Pouch is set low (`gun.zs:452-456`), and a slide can be racked at any time (`gun.zs:289`). With a gun in that hand each of those would steal a shot. Two pistols fired side by side have their fists 10 to 15 cm apart, inside both zones. So the magazine is taken only from below, and the slide only while it is waiting.

**His Grab setting.** The kit lets him grab with the trigger, the grip or Use (`gun.zs:202-203`).

- **Trigger,** the default: as above.
- **Use:** works for either hand as it stands.
- **Grip:** the off hand’s grip can be read (keys 443 and 436, `forge2/kit/extras.zs:280-286`), and every press of it with the hands together starts the engine’s hold. Build steps 3 to 5 make that harmless on PC. The main hand’s grip sends no key while it is the shift for the second button set (`gl_openvr.cpp:1631-1634`), so the main hand grabs with its trigger whatever the setting.

**On his own buttons.** His layout is RSQoopaControls, read from `RSQ_UBQSeries/design/controls/CONTROLS.md` at commit `90b7b42`. The reload rebinds nothing and adds no button.

| What the hand does | His button | Why |
| --- | --- | --- |
| The left hand closes, working on the right gun | Left trigger | It is off-hand fire (`CONTROLS.md:107`), which the kit reads as the grab |
| The right hand closes, working on the left gun | Right trigger | It is main-hand fire (`CONTROLS.md:121`) |
| A magazine is let go with no hand on it | Right grip + right stick down | His “reload both guns / drop mag (one gun)” (`CONTROLS.md:124`). Not needed once a hand can pull the magazine. It stays |
| Left grip | Not used by the reload | It is the series’ grab: the Rig’s holsters, the flare at the hip, the headlock, Distance Grab (`CONTROLS.md:108`, `:149`; `F1_CORE.md:20`, `:39`). At the hip it would holster the gun or draw a flare, and with the hands together it starts the engine’s hold. So the two-gun grab stays on the trigger |
| Right grip | Cannot be a grab | It is the modifier and sends no key (`CONTROLS.md:122`). Held, it turns either trigger into alt fire, and the kit counts that as the same grab (`gun.zs:203`) |

### Where the hip is

Only the head and two hands are tracked, so the hip belongs to a body that is worked out. The place is a ball 16 cm in front of the working hand’s own hip and 5 cm above it.

- **With RSQ Tactical Rig loaded,** the kit asks the Rig. Its services give each hip holster’s centre on the map and the body’s heading (`TacticalRig/zscript/rsqtr/hooks.zs:29`, `:270-279`; `body.zs:1014-1024`). The Rig’s hips default to 18 cm either side and 70 cm under the eyes (`rig.zs:141-153`). His Rig Length, Body Scale, seated places and recentring then move the place with the holsters.
- **Without the Rig,** the kit keeps its own heading by the Rig’s rules in small: a turn of 10 degrees or more in one tic is a snap turn and carries the body (BD Reloaded’s number, `flick.zs:72`); a held turn stick carries it; a head held more than 45 degrees off for half a second pulls it round, unless a hand is at its hip. Height is 65 cm under the eyes standing. Under a head height of 1.2 m, read from `HmdPosition` (`hw_vrmodes.cpp:445`), it uses seated places: 30 cm forward, 55 cm down.
- **The one setting:** Belt height, in centimetres. Sideways and forward are forgiven by the size of the ball. Height is what differs between people and chairs.
- **No body found:** the place is anywhere below the chest, 40 cm under the eyes, as his Pouch setting has it now (`gun.zs:455`).

### What it stays clear of

| Other move | What it reads | Why they do not collide |
| --- | --- | --- |
| Flick down | The barrel dropping 45 degrees in four tics (`gun.zs:178-189`) | It is not read on a gun whose hand is working. On the gun being loaded it is already ignored while a magazine is in the hand or going in (`gun.zs:172`) |
| Point down and shoot | The trigger with the barrel 60 degrees down (`gun.zs:706`) | The trigger rule is tested first, so a pull that is a grab never reaches it |
| Sideways throw of an empty magazine | The gun hand’s speed across the gun (`tricks.zs:55-61`) | It reads the gun’s own hand. It stays, as a quicker first move |
| One-hand pump snap and toss | The gun hand’s speed up and down (`gun.zs:266-278`) | They stay. With two guns they are already the only way (`gun.zs:282`) |
| Rig holsters and grenades | A grip press inside a place (`rig.zs:840-856`, `:3472`) | The reload uses the trigger. With Grab set to the grip, a grab at the hip is also a holster press: the hip grab should then be the trigger |
| Rig ammo pouch | The free hand’s grab (`hooks.zs:15`) | With two guns out there is no free hand |
| The engine’s hold | The off grip with the hands under 50 cm | Not used. A stray squeeze is made harmless by build steps 3 to 5 |

### Rules that hold for all seven

- **The distances are the free-hand reload’s own.** A magazine is caught within 11 cm of the well’s line, times Reload Assist, at any tilt, and is home when its top is within 6 cm of the well’s mouth (`gun.zs:504-506`, `:520`). Shells go in when any part is within 8 cm of the port (`gun.zs:20`, `:568-570`).
- **Any gun can hang, and any gun can be loaded.** A pistol hand can load a shotgun and the other way round.
- **One at a time.** While a hand works, its own gun hangs and does not fire.
- **A gun with its magazine out still fires the round in its chamber** (`gun.zs:99`).
- **A magazine let go on the way** goes back to what he carries, or drops with its rounds in it if he keeps ammo in magazines (`gun.zs:500`, `:658`).
- **The easy ways finish a half-done reload.** The button or a flick down loads a gun that is standing empty (`gun.zs:495`).

### The seven guns

| Gun | The old one out | The new one in | Slide, handle, pump or breech |
| --- | --- | --- | --- |
| Pistol: box magazine of 14, slide (`examples/vanilla/pistol.py:96-97`) | Hand under the grip, close, pull down 9 cm (`gun.zs:478`, `:485-487`). Or the sideways sweep when it is empty | Hip, close: a full one is in the hand (`gun.zs:490-493`). Push it up the well: caught, then home (`gun.zs:501-520`) | Hand on the slide, close, pull back seven tenths of the way, let go. It runs home and feeds (`gun.zs:289-292`, `:305`, `:321-324`). Alt fire also lets a slide that stayed open run home (`gun.zs:839-843`) |
| Chaingun: box of 100 under the body (`chaingun.py:144`) | As the pistol | As the pistol | If its model has a charging handle, as the slide. If not, it feeds when the box is home (`gun.zs:634`) |
| Plasma rifle: cell of 40 (`plasma.py:211`) | As the pistol | As the pistol | As the chaingun |
| Pump shotgun: tube of 7 through a port (`shotgun.py:132-133`) | Nothing to take out | Hip, close: shells are in the hand, as many as his Shells setting gives (`gun.zs:559-562`). Touch the port and one goes in. Lift away and touch again (`gun.zs:568-577`) | Hand on the pump, no button, back and forward (`gun.zs:255-262`, `:305-306`). The one-hand snap and the toss stay |
| Super shotgun: breaks open, 2 shells (`ssg.py:107-108`) | Hand on the barrels, close, pull down 5.5 cm: it opens and the empties fly out (`gun.zs:390-393`, `:406`). Or snap the gun down (`gun.zs:396`) | Hip, close: the missing shells are in the hand (`gun.zs:423-426`). Bring them to the breech (`gun.zs:431-434`) | Hand on the forend, close: it shuts (`gun.zs:398`). Or snap the gun up (`gun.zs:397`) |
| Rocket launcher: drum of 5 from behind (`rocket.py:155`) | Nothing to take out | Hip, close: a rocket is in the hand. Touch it to the back of the drum, one a touch (`gun.zs:559-577`) | No part to work. It chambers by itself (`gun.zs:575`) |
| BFG: the plasma rifle’s cell, two shots (`bfg_new.py:43`) | The reload button lets the cell go early, and a spent one falls out by itself after its last shot (`CellOut`, `SpentCell`: `gun.zs:559-560`, `:684-704`, `:754` at commit `c61dafd`). No hand is needed for it | It loads as shells do, not as a magazine. Hip, close: one cell is in the hand, shown as the plasma rifle’s (`gun.zs:149-151`). Touch it to the port and it goes in whole, two shots. A new one is not taken while the old one is in (`gun.zs:561-574` at `c61dafd`) | No part to work |

The rocket launcher and the BFG reload only when he switches that on for them (`rocket_new.py:24`, `bfg_new.py:43`). Until then they shoot from what he carries.

The super shotgun’s snap open and snap shut run only inside the by-hand test today (`gun.zs:386`), so with two guns they do not run at all. Step 1 lets them through with the rest.

## How to build it in the kit

Five steps, smallest useful piece first. Step 1 is the reload and can be felt by itself. Step 2 is what is seen. Steps 3 to 5 make the engine’s hold harmless. Every sketch is ZScript in the kit’s own style and has not been compiled. Line numbers are `forge2/kit/` at Forge2 commit `b332159`.

### What changes, and where

| Step | File and function | Change |
| --- | --- | --- |
| 1 | `gun.zs` `Tend` (192-345) at 199-213; new `Other`, `Reach`, `Lent`; `AtPouch` (452-456) | A gun in the other hand no longer stops that hand working. Its trigger takes hold only where there is something to take hold of |
| 1 | `gun.zs` `A_Shoot` (700), `A_Build` (784), `A_Selector` (836), `DippedDown` (178) | A working hand’s gun does not fire and reads no flick |
| 1 | `extras.zs` `@P@_Game`: new `Slot`, `BeltTick`; `InputProcess` (282-286); `WorldTick` (364-422) | Where the hips are. The turn stick’s keys are passed on like the grip’s |
| 2 | `gun.zs` `Placed` (1177-1225), `ModifyBobPivotLayer3D` (1239-1250), `Layers` (918-957), `PutAway` (961-968) | The working hand’s gun hangs. The magazine is seen in the fist. No second glove |
| 2 | `forge2/gun.py:1158-1159`; `one.zs:82` | Every gun’s hand can show every gun’s magazine |
| 3 | `gun.zs` `A_GunReady` (886) | The other hand’s gun starts its own shot while the hold is on |
| 4 | `hand.zs` `@P@_At`: new `Turned`, `Mul`, `Through`, `DrawnMain`, `Line` | The drawing routine |
| 4 | `gun.zs` `Layer` (889-909), `Wear` (910-917), `ModifyBobLayer3D` (1146-1176), `ModifyBobPivotLayer3D` (1239-1250) | The stand-in owns the other gun’s layers while the hold is on |
| 4 | `forge2/gun.py:869` | A second MODELDEF block per gun, for the stand-in |
| 5 | `hand.zs` `Axes` (48-59); `gun.zs` `A_Shoot`, `ModifyBobLayer3D` | PC only: the main gun measured, drawn and fired on its own aim |

Nothing changes in `twin.zs`, `parts.zs` or the free hand. Parts are not swapped with two guns out: `Swaps` is passed `both && !two` (`gun.zs:250`). The other hand’s gun carries no attachments (`parts.zs:25`), so they need no stand-in.

**New actors:** one, `@P@_Shade`, an `Inventory` item that owns the stand-in layers in step 4.

**New layers:** two. The magazine in a gun hand’s fist uses the free hand’s id, 2321 (2351 for the other hand). The stand-in’s gun body is id 2326 (2356). Ids 2325 to 2329 are unused (`gun.zs:11-13`, `extras.zs:42`, `parts.zs:9`).

**New settings:** one row. Belt height, in centimetres, 0. The hand reload has no switch of its own. It is there whenever his Reload setting is by hand, as it is for one gun (`gun.zs:209`).

### Step 1: the other hand works with a gun in it

This is the reload: four small changes in `gun.zs` and one place on the body. After it he can do every move in the tables above. What he sees comes in step 2.

**The other hand counts.** In `Tend`, where the free hand is found (`gun.zs:199-213`). The lines marked new are new; the rest stand there now.

```
let fh = @P@_FreeHand(p.player.OffhandWeapon);
let og = Other(p); bool two = og != null;                          // new: a gun of this set in the other hand
braced = fh && (p.player.WeaponState & WF_TWOHANDSTABILIZED);
int b = p.player.cmd.buttons;
int with = @P@_At.Opt(p, "grab", 0);
int theirs = side ? (BT_ATTACK | BT_ALTATTACK) : (BT_OFFHANDATTACK | BT_OFFHANDALTATTACK);   // new: the OTHER hand's trigger, whichever hand that is
bool trig = with == 1 && !side ? @P@_Game.Grip(p) : with == 2 ? (b & BT_USE) != 0 : (b & theirs) != 0;
bool off = trig, press = off && !wasOff;
bool rel = (b & (BT_RELOAD | BT_MAINHANDRELOAD | BT_OFFHANDRELOAD)) != 0, relPress = AskedFor(p, rel && !wasRel);
if (two) byButton = false;                                         // new: with two guns the button loads them, as it does today
...
bool both = (fh || two) && @P@_At.Good(p, side) && @P@_At.Good(p, 1 - side), byHand = both && (how == 0 || loading == BELT);
...
Vector3 hand = both ? InMe(p, @P@_At.At(p, 1 - side, (-1.5, 0, -4.2))) : (0, 0, 0);
if (two)                                                           // new
{
	if (press && byHand && Reach(p, hand)) has = true; else press = false;   // a pull anywhere else is its own gun's shot
	if (!trig || !byHand) has = false;
	off = trig = has;
}
else has = false;
```

`byButton` matters because one gun with a free hand makes the button stop short: it only lets the magazine go (`gun.zs:476`). With two guns the button has to go on loading both.

**Where a trigger is a hand.**

```
bool has;                // the other hand has a gun in it, and has hold of something of mine or is bringing me something
const HIP_CM = 14.0;
@P@_Gun Other(PlayerPawn p)
{
	let o = @P@_Gun(side ? p.player.ReadyWeapon : p.player.OffhandWeapon);
	return o && o != self && o.side != side && !o.bareFist ? o : null;
}
// A GUN IN THE OTHER HAND: its trigger takes hold only where there is something to take hold of. `hand` is that hand in my frame, cm.
bool Reach(PlayerPawn p, Vector3 hand)
{
	if (Direct()) return false;
	if (racking || pulling || phase == OUTHAND || phase == CARRY || phase == INSERT) return true;
	bool wants = works == BREAKS ? opened && rack >= rackCm && rounds < clipSize : loading == SHELLS ? rounds < Cap() : !magIn && (phase == EMPTY || phase == BYSELF);
	if (wants && Any() && AtPouch(p, hand)) return true;                 // at its own hip
	if (works == BREAKS) return (spent || opened) && min((hand - knobAt).Length(), (hand - Swung(knobAt)).Length()) < GRAB_PUMP * assist;
	if (hasRack && works != PUMP && magIn && rounds > 0 && !chamber && (hand - (knobAt - (rack, 0, 0))).Length() < GRAB * assist) return true;   // waiting to be racked
	Vector3 m = hand - magGrabAt;
	return loading == MAGAZINE && magIn && phase == IDLE && Up(m) < 0 && m.Length() < GRAB * assist;   // from under it, never from beside it
}
```

**The hip is the pouch.** `AtPouch` reads `OffhandPos` whatever hand is working (`gun.zs:455`), and by default is true anywhere away from the gun.

```
bool AtPouch(PlayerPawn p, Vector3 hand)
{
	if ((hand - wellAt).Length() < POUCH_MIN) return false;
	Vector3 at = side ? p.AttackPos : p.OffhandPos;                     // the working hand
	double low = p.player.viewz - 0.4 * @P@_At.F('vr_vunits_per_meter', 34) / @P@_At.PS();
	if (!Other(p)) return @P@_At.Opt(p, "pouch", 0) == 0 || at.z < low;   // one gun: as now
	Vector3 hip; bool there;
	[hip, there] = @P@_Game.Slot(p, 1 - side);                          // two guns: a real place, in front of that hand's own hip
	if (!there) return at.z < low;
	Vector3 d = at - hip; d.z *= @P@_At.PS();
	return d.Length() < HIP_CM * assist * @P@_At.F('vr_vunits_per_meter', 34) * 0.01;
}
```

**The working hand’s gun does not fire.**

```
// my trigger is my hand's fingers just now: the hand is at work on the other gun
bool Lent(PlayerPawn p) { let o = Other(p); return o && o.has; }

// A_Shoot, straight after Swing (704)
if (w.Lent(p)) { w.heldOver = true; player.SetPsprite(invoker.Psp(), w.FindState("DryHold")); return; }
// A_Build, first line (786)
if (invoker.building == 0 && invoker.Lent(PlayerPawn(self))) { player.SetPsprite(invoker.Psp(), invoker.FindState("DryHold")); return; }
// A_Selector, after its first line (838)
if (invoker.Lent(p)) return;
// DippedDown, with the other tests (180)
... || Lent(p)
```

The order holds without any waiting. Every layer’s state runs before any trigger is acted on (`player.zs:551-588`). So the gun being loaded sees the pull in `Tend` and sets `has` in the same tic, before the working hand’s gun reaches `A_Shoot`. `DryHold` is the state the kit already uses for a pull that is not a shot (`gun.zs:709`, `one.zs:53-56`).

**Where the hip is.** `Slot(p, hand)` gives the place in front of that hand’s hip, on the map. With the Rig loaded its services answer. Without it the kit keeps its own heading: `BeltTick` runs once a tic for each player from `WorldTick`, and its last argument is true while a hand is at its hip.

```
extend class @P@_Game
{
	double beltYaw[MAXPLAYERS], beltWas[MAXPLAYERS]; int beltOff[MAXPLAYERS]; bool beltSet[MAXPLAYERS], stick[MAXPLAYERS];
	const BELT_F = 0.16; const BELT_UP = 0.05;          // metres: in front of the hip's centre, and above it
	// the place in front of that hand's hip, on the map. false: no belt this tic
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
	// the kit's own heading for the body (WorldTick, once a tic a player; atBelt: a working hand is at its hip)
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

### Step 2: what is seen

Three things, all on the working hand’s own gun.

**Its gun hangs.** The twirl trick already turns a whole gun about the trigger finger and leaves the hand where it is (`gun.zs:1213`, `:1246`; `tricks.zs:40-53`). Hanging is that turn held at one angle.

```
double hang, hangWas; const HANG_DEG = -100.0;         // muzzle down, the way a gun being put away turns (1183)
// Tend, with the other "was" lines (196)
hangWas = hang;
hang = Lent(p) ? min(1.0, hang + 0.25) : max(0.0, hang - 0.34);
// Placed, beside the twirl (1213)
double hg = hangWas + (hang - hangWas) * f;
if (hg > 0 && layer != L_HAND && layer != L_HELD) r.y += HANG_DEG * hg * hg * (3 - 2 * hg);
// ModifyBobPivotLayer3D (1246), and the two other places that test "twirl != 0" to pick the pivot (1199, 1223)
if ((twirl != 0 || hang > 0 || hangWas > 0) && layer != L_HAND && layer != L_HELD) return Pin(trigAt);
```

The generator writes `trigAt` for every gun (`forge2/gun.py:1292`). A design that leaves the trigger’s place out gets zero there, and that gun turns about the grip instead.

**The magazine is in the fist.** The free hand shows what it carries on a layer of its own: a model of that gun’s magazine, placed in the hand (`extras.zs:88-100`; `forge2/gun.py:1158-1159`). The working hand’s gun shows the same model on the same layer id.

```
const L_HELD = 2321;                                   // the free hand's id for the same thing (extras.zs 42)
// Layers, at its end
let o = Other(p); bool carry = o && o.has && o.phase == CARRY;
Layer(p, L_HELD, "PartShow", carry);
if (carry)
{
	let ps = p.player.FindPSprite(L_HELD + side * 30);
	Name n = o.HandCode() .. (side ? "J" : "X");       // J: the off hand's, as the free hand has it. X: the same model built for the main hand
	if (ps) { ps.Sprite = GetSpriteIndex(n); ps.Frame = o.stack > 0 ? o.Gone(o.clock) : 0; ps.bAddBob = false; }
}
// PutAway: NoLayers leaves this id alone (960), so it is taken down here, and only if it is this gun's
let h = p.player.FindPSprite(L_HELD + side * 30);
if (h && h.Caller == self) p.player.SetPsprite(L_HELD + side * 30, null);
```

**The generator.** The engine finds a layer’s model by the exact class of the layer’s owner and does not look at parent classes (`models.cpp:1149-1165`). Today the held magazines are shown only under the free hand’s class (`gun.py:1159`). Each one must also be shown under every gun class of the set: as `J` under each `Twin` class, and as a new `X` under each main-hand gun, built the other way round as the `left` switch at `gun.py:1158` does. Seven guns make 49 small entries each way. `X` also joins the sprite names each gun declares (`one.zs:82`). I have read those lines of the generator, not all of it.

**No second glove.** With a free hand, the gun being worked draws that hand on itself while it holds a part, and the free hand hides its own (`gun.zs:938-944`, `extras.zs:70`). With a gun in the working hand that would show one hand twice. So with two guns out the worked gun draws no glove: `look >= 3 && !Other(p)` in those lines. The fist he sees is always where his hand is.

**If the hanging gun is not wanted:** leave `hang` out and move the carried magazine instead, to under the butt of the working hand’s gun. That is one offset on `L_HELD` in `Placed`, and the same offset where `LoadMagazine` measures the magazine’s top (`gun.zs:501`). The moves do not change.

### Step 3: the other hand’s gun fires through the hold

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

The reload needs nothing: `Tend` reads the reload button itself (`gun.zs:205`) and already runs every tic.

### Step 4: the stand-in, so the other gun stays visible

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

**The stand-in owns the layers.** While the hold is on, the other hand’s gun passes `@P@_Shade` as the owner in every `Layer` call. `Layer` already takes an owner (`gun.zs:889`). The engine then draws those layers with the main hand and still asks this gun where they go.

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

### Step 5: the main gun on its own aim, PC only

With two guns out, the hold on and `vr_mode` 10:

- **Drawn.** The main gun’s own answers in `ModifyBobLayer3D` go through `Through` with `o` as `Turned(AttackAngle, AttackPitch, -AttackRoll)` and `d` as zero.
- **Measured.** `Axes` for hand 0 builds its three axes from the same fields instead of asking `AttackDir`. Then the reload’s distances, the casings and the flash all sit where the gun is drawn.
- **Fired.** The two angles below are added to what `A_Shoot` passes to `A_FireBullets` and `A_FireProjectile` (`gun.zs:753`, `:760`).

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

Through the hand’s matrix a positive pitch offset is up, not down (`hw_vrmodes.cpp:406-411`), which is why the kit’s own `Dir(p, hand, 0, 90)` is its up axis (`hand.zs:58`). The kit’s exact-shot printout (`gun.zs:754-766`) will show at once if a sign here is wrong.

### Not in the five steps: the keeper, for Quest

If the main gun’s swing on Quest ever matters enough, the alias route from the section above is three KEYCONF lines and one Controls row. It is not needed on PC once step 5 is in.

```
alias @p@_keep "vr_two_handed_weapons $@p@_hold; wait 2; @p@_keep"
alias +@p@_dual "+user3; @p@_keep_once"
alias -@p@_dual "-user3"
```

`@p@_hold` is a mod cvar that play code sets: off while two guns are out and the latch is not set, his own value otherwise. `@p@_keep_once` has to start `@p@_keep` only the first time, and how best to do that is not settled. An alias may be named with a leading `+` sign. The alias command puts no test on the name (c\_dispatch.cpp:813-832), and a key bound to it runs the matching minus name on release (c\_bind.cpp:897-910).

## What only his hands can settle

Five tries, each under a minute. All five can be done on the build he has now.

1. **The accident as it is today.** Two pistols out, hands together, squeeze and hold the left grip. The left pistol should vanish and the right one swing to point at the left hand. Fire the right one: the shots should go along that line. If the right pistol does not swing, my reading of `gl_openvr.cpp:1742-1755` is wrong for his setup and step 5 is not needed. This also shows which control his controllers report as the grip.
2. **The stuck latch.** Squeeze as above, keep holding, open the menu, let go with the menu open, close it. The left pistol should stay gone until he squeezes and lets go again. If it comes back by itself, the stuck case does not happen on his PC.
3. **Side by side.** Two pistols out, held the way he fires both at once. How far apart are the fists? Under about 15 cm they are inside each other’s grab zones, and the trigger rule has to stay as narrow as it is. Wider, and it can be loosened.
4. **His hip.** One pistol, with Pouch set so that a magazine is only taken low. Take ten magazines without looking. Where does the hand go: in front of the hip, beside it, behind it? That sets the numbers in `Slot` and the size of the ball.
5. **From below.** One pistol. Pull its magazine out by hand ten times. Does the hand come from under the grip every time, or sometimes from the side? From the side does not count with two guns out.

## The last page: a wish for REMA

This page needs an engine change. It is a separate wish for UZDXREMA and no part of the stock answer above.

One small change would make two guns never latch at all: let the weapon say no. In REMA’s copy of the latch block (`gl_openvr.cpp:1717-1728` here, and its OpenXR twin), before the latch is set, ask the play side. The simplest form is a script virtual on `PlayerPawn`, `CanStabilise()`, which answers true by default. A set answers false while the other hand holds a real gun. About ten lines of C++.

With that, steps 4 and 5 and the keeper are not needed on REMA. The hand reload itself is the same script on both engines.

Four more, in the order I would want them:

| Wish | Where | What it buys |
| --- | --- | --- |
| Clear the latch when it cannot be let go: a menu opens, the game pauses, the setting goes off, a new map starts | beside `gl_openvr.cpp:1704` | The stuck latch is gone for every mod |
| A hand for each layer: a field on the layer, read where the hand is chosen and where the skip is made | `models.cpp:221`, `hw_weapon.cpp:256`, `:832`, `:917` | Any actor’s layer in either hand. No stand-ins, and the avatar’s arms sit on the right hand for free |
| The controller’s own angles always in the fields, on both builds, and the drawn aim in two new ones | `gl_openvr.cpp:2531-2537`, `hw_openxrdevice.cpp:587-590` | Script never has to rebuild one from the other, and Quest gets what PC has |
| The grips as buttons in the ticcmd | `gl_openvr.cpp:2041-2044`, `:2091-2094` | A grip can be read with the main grip held, and in a netgame |

And one fix found on the way: `hw_weapon.cpp:973` calls `ModifyBobPivotLayer3D` with the pivot’s three numbers in front of the layer and the fraction, which the script side does not declare (`weapons.zs:48`). The kit works round it today.
