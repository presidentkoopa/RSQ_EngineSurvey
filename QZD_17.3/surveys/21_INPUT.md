# 21 — Input: how a mod receives a button press, on a VR controller and on a keyboard

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag.

**Second source, for the Quest build:** the `QuestZDoom:` prefix marks the wrapper repository
`github.com/emawind84/QuestZDoom` at its tag `qzd17.3`, whose engine submodule is pinned to the engine tag
above. It holds the native OpenXR layer that the Android makefile names as `../../QzDoom/*`
(`mobile/Android_src.mk:557-565`). The file names `OpenXrInput.cpp`, `VrInputDefault.cpp`,
`VrInputCommon.cpp`, `QzDoom_OpenXR.cpp`, `TBXR_Common.cpp` and `TBXR_Common.h` exist only there; after a
first full citation they are shortened to the file name and always mean
`QuestZDoom:Projects/Android/jni/QzDoom/<file>`.

**The question:** on a stock QZD 17.3 install, with only mod lumps (ZScript, ACS, KEYCONF, MENUDEF,
CVARINFO), how does a mod receive player input, on a VR controller and on a keyboard, and what are the
limits?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour claims
say "by source reading". The Quest standalone build is the main target: its controller mapping is traced
through the wrapper's native layer (§9), and the PC OpenVR port is described only where it differs.

**Already covered elsewhere (linked, not repeated):** the VR pose fields and the per-hand weapon system are
in `00_CAPABILITIES.md` §1 and §2. Vehicle use of the move axes is in `02_VEHICLES.md` §3 and §4. The
"button plus pose instead of a gesture" advice is in `99_OVERLOOKED.md` §3. This report corrects several
details of those files; see the last section.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Read every held button of every player each tic (`player.cmd.buttons`) | EXISTS | S | §3 |
| 2 | Edge-detect press and release (`player.oldbuttons`) | EXISTS | S | §3 |
| 3 | Per-hand fire, alt-fire and reload bits (`BT_OFFHANDATTACK` and friends) | EXISTS | S | §2.2, §4 |
| 4 | Four user buttons that jump the held weapon to `User1`..`User4`, per hand | EXISTS | S | §4 |
| 5 | Use the same four user bits for a non-weapon ability | EXISTS (clashes with any weapon that opts in; unbound in every VR preset) | S | §3, §4 |
| 6 | Add a 5th, 6th... custom **ticcmd** button | **WALL** | — | §12 |
| 7 | Add any number of custom **named** actions with their own rows in the Controls menu | EXISTS (KEYCONF) | S | §5 |
| 8 | Carry a custom action into play code, netplay-safe | EXISTS (`netevent`, `use`, `pukename`, user CVAR) | S | §6 |
| 9 | See raw key events before the bind system (`InputProcess`) | EXISTS | S | §7 |
| 10 | VR controller buttons arrive in `InputProcess` | EXISTS, on Quest and on PC OpenVR, by source reading | S | §7.2, §9 |
| 11 | VR controller buttons arrive in `UiProcess` | No. Quest never generates a GUI event | — | §7.3 |
| 12 | Read the thumbstick as an analogue value | Partly: the move stick lands in `cmd.forwardmove`/`cmd.sidemove` on a 2.2-power curve (rotated if `vr_move_use_offhand` is on). The turn stick is not separable from head yaw, except in cinema mode (HACK, §8.2) | S | §8 |
| 13 | Read the trigger or grip as an analogue value | **WALL**: thresholded at 0.5 in the native layer | — | §9.1, §9.5 |
| 14 | Thumb-rest touch as a bindable key (`Joy5`-`Joy8`) | EXISTS on Quest, but not reliably free: unbound in every VR preset lump, bound to weapon cycling, pause and menu in the first-launch state (by source, §9.4; confirm on device). Compiled out on PC | S | §9.2, §9.4 |
| 14a | Finger-on-button, finger-on-stick, finger-on-trigger touch | **WALL**: read and discarded | — | §9.1, §9.5 |
| 15 | Know which physical controller button was pressed, independent of binds | HACK (`InputProcess` key codes; they change with three player cvars) | S | §9.2, §9.3 |
| 16 | Give the mod default binds on a VR controller | HACK: `defaultbind` only takes free keys. On Quest only three usable keys are free in every default state: grip + move stick right, left and down (`Axis5Plus`, `Axis5Minus`, `Axis6Minus`). Grip + move stick up and the thumb-rest touches are free under the VR preset lumps but bound in the first-launch state (by source, §9.4; confirm on device). Ship Controls rows | S | §5.3, §9.4 |
| 17 | Rebind or unbind the player's keys from script | **WALL** outside menu code | — | §5.4 |
| 18 | Weapon slots, next/prev weapon, per hand | EXISTS | S | §10 |
| 19 | Read mouse movement in script | EXISTS (`InputProcess`, `Type_Mouse`), flat-screen only | S | §11 |
| 20 | Joystick axis values in script | **WALL** (config getters only) | — | §11 |
| 21 | Touchscreen input | **WALL** (no touch event type exists) | — | §11 |
| 22 | Trigger a rumble from an input | See `00_CAPABILITIES.md` §1.6-§1.6a | — | — |

---

## 1. Ten facts that shape all input work

1. **There are two channels, and only one is synced.** A key press becomes either a bit or number in the
   **ticcmd** (built at `src/g_game.cpp:677-919`, sent to every peer, replayed in demos), or a **console
   command string** run on the local machine only (`src/common/console/c_bind.cpp:849-917`). A console
   command reaches play code safely only through a net command: `netevent`, `use`, `puke`/`pukename`, or a
   `user` CVAR (§6).
2. **The ticcmd has 29 button bits and all 29 are assigned.** `uint32_t buttons` plus five shorts
   (`src/d_protocol.h:64-73`). The net packer carries bits 0-28 only (`src/d_protocol.cpp:201-223`,
   `:262-265`); the header says so (`src/d_event.h:38`). Bits 29-31 do not survive the network.
3. **This fork spent four bits on the off hand.** `BT_OFFHANDATTACK`, `BT_OFFHANDALTATTACK`,
   `BT_OFFHANDRELOAD` are new at bits 26-28, and `BT_MAINHANDRELOAD` took bit 20 from `BT_SHOWSCORES`,
   which is now 0 (`src/d_event.h:65`, `:74-77`).
4. **Keys are bound to strings, not to functions.** A bind is `key -> command text`
   (`src/common/console/c_bind.h:64-68`). `+name` presses an engine action button if one has that name,
   otherwise it runs a command or alias called `+name`; key-up rewrites the first character to `-`
   (`c_bind.cpp:898-910`; `src/common/console/c_dispatch.cpp:242-260`).
5. **A mod cannot add an engine action button.** The 36 button names are a fixed C++ table
   (`src/d_main.cpp:2722-2759`, registered at `:3736`). A mod's `+rs_x` is always an alias pair.
6. **KEYCONF accepts exactly nine commands** (`c_dispatch.cpp:178-189`, enforced at `:223-240`). Everything
   else prints "Invalid command for KEYCONF".
7. **A VR controller is a keyboard to the engine.** On Quest every controller button, grip, trigger and
   stick-past-threshold is posted by the native layer as an ordinary `EV_KeyDown`/`EV_KeyUp` with a
   keyboard, gamepad or mouse-wheel key code (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:311-564`;
   `src/common/engine/m_joy.cpp:328-345`). It then goes through the same bind table as a real keyboard.
   One exception: with `vr_secondary_button_mappings` on (the default) the dominant grip is a shift layer
   and posts no key of its own (`VrInputDefault.cpp:52-55`, `:369-372`).
   The PC OpenVR port does the same (`src/rendering/gl/stereo3d/gl_openvr.cpp:1871-2266`).
8. **In VR the keyboard move and turn buttons are disconnected from motion.** `G_BuildTiccmd` skips
   `+forward`, `+back`, `+moveleft`, `+moveright`, `+left`, `+right`, `+lookup`, `+lookdown` for movement
   when `IsVR()` (`g_game.cpp:722-763`), but still sets their `BT_` bits (`g_game.cpp:786-793`). Movement
   comes from the stick; yaw and pitch come from the headset (§8).
9. **On Quest the controller is the only input device, and it is read in the wrapper repository.** The
   Android makefile compiles `OpenXrInput.cpp`, `VrInputCommon.cpp` and `VrInputDefault.cpp` from outside
   the engine tree (`mobile/Android_src.mk:557-565`); they are in the `QuestZDoom:` repository (§9). The
   engine's own Android input files are empty stubs (`src/posix/nosdl/i_input.cpp:50-60`,
   `src/posix/nosdl/i_joystick.cpp:53-63`), so no keyboard, mouse, gamepad or GUI event exists on Quest
   (§7.2, §7.3). Triggers and grips are thresholded to on/off at 0.5 before the engine sees them
   (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:463-464`, `:469-470`).
10. **Opening a menu releases every held button.** `M_StartControlPanel` calls `M_ResetButtonStates`
    (`src/common/menu/menu.cpp:442`, `:456-463`). So does changing `vr_control_scheme`
    (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:96-99`).

---

## 2. The full surface

### 2.1 The ticcmd / `UserCmd`

Produced by reading the struct in `src/d_protocol.h:64-73` and its script mirror in
`wadsrc/static/zscript/actors/player/player.zs:2-11`, then following each field through
`G_BuildTiccmd` (`src/g_game.cpp:677-919`).

| Field | C++ | ZScript | What writes it (keyboard) | What writes it (VR) | Range |
|---|---|---|---|---|---|
| `buttons` | `d_protocol.h:66` | `player.zs:4` | action buttons, `g_game.cpp:767-797`; `BT_TURN180` at `:881-885` | same code, from controller key binds | bits 0-28 (§2.2) |
| `pitch` | `d_protocol.h:67` | `player.zs:5` | mouse and `+lookup/+lookdown` through `G_AddViewPitch` (`g_game.cpp:942-981`), stored at `:849` | headset pitch change since last frame (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:729-732`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:219`) | signed 16-bit, 65536 = full circle. `-32768` means "center view" (`player.zs:1474-1480`) |
| `yaw` | `d_protocol.h:68` | `player.zs:6` | mouse, `+left/+right`, joystick yaw through `G_AddViewAngle` (`g_game.cpp:983-996`), stored at `:875` | headset yaw change **plus snap/smooth turn** since last frame (`hw_openxrdevice.cpp:714-716`; `QzDoom_OpenXR.cpp:218`; PC: `gl_openvr.cpp:1433-1435`, `src/QzDoom/qzdoom_common.cpp:119`) | signed 16-bit, 65536 = full circle (`player.zs:1363`) |
| `roll` | `d_protocol.h:69` | `player.zs:7` | nothing in `g_game.cpp` writes it (search: `grep -n "ucmd.roll" src/g_game.cpp`, no hits) | nothing | always 0 from the local player |
| `forwardmove` | `d_protocol.h:70` | `player.zs:8` | `+forward/+back` (`g_game.cpp:755-758`), joystick (`:826`), mouse-forward (`:832`) | stick only (§8) | multiples of 256, clamped to +/-127*256 (`g_game.cpp:873`, `:918`) |
| `sidemove` | `d_protocol.h:71` | `player.zs:9` | `+moveleft/+moveright` (`:761-764`), joystick (`:825`), strafe-mouse (`:858`) | stick only (§8) | same (`g_game.cpp:874`, `:919`) |
| `upmove` | `d_protocol.h:72` | `player.zs:10` | `+moveup/+movedown` +/-256 or +/-768 (`g_game.cpp:219`, `:741-744`), joystick up axis x2048 (`:827`), `land` = -32768 (`:851-855`) | same code | not clamped at build (`:876`); the pawn clamps to +/-0x300 when it uses it (`player.zs:1580`) |

Walk and run magnitudes come from `forwardmove[2]`/`sidemove[2]`, which this fork recomputes from
`vr_move_speed`, `vr_walk_multiplier` and `vr_run_multiplier` (`g_game.cpp:265-295`). With the source
defaults (`vr_move_speed` 19, both multipliers 1.0, `hw_vrmodes.cpp:153-164`) and the stock
`normforwardmove = 0x19, 0x32` (`wadsrc/static/mapinfo/mindefaults.txt:39`) the arithmetic gives 19 and 38,
so a full push is 19x256 walking and 38x256 running. That is by arithmetic on the source, not measured.

Which speed index is used: `speed = +speed XOR cl_run` (`g_game.cpp:695`).

The ticcmd is built once per game tic after pending events are processed (`src/d_net.cpp:1003-1008`).

### 2.2 Every `BT_` bit

Produced by `grep -n "BT_" wadsrc/static/zscript/constants.zs src/d_event.h` and by matching each to its
`ButtonDown` line in `g_game.cpp:767-797`. "Bind" is the action-button name from `d_main.cpp:2722-2759`.

| Bit | Constant | `constants.zs` | `d_event.h` | Bind | Set at `g_game.cpp` | Engine use |
|---|---|---|---|---|---|---|
| 0 | `BT_ATTACK` | `:834` | `:42` | `+attack` | `:767` | main-hand fire (`player.zs:473`, `:478`) |
| 1 | `BT_USE` | `:835` | `:43` | `+use` | `:769` | use lines, respawn (`player.zs:811-814`) |
| 2 | `BT_JUMP` | `:836` | `:44` | `+jump` | `:770` | jump (`player.zs:1518`) |
| 3 | `BT_CROUCH` | `:837` | `:45` | `+crouch` | `:771` | crouch (`player.zs:1215-1217`) |
| 4 | `BT_TURN180` | `:838` | `:46` | `turn180` (a command, not a `+` button, `g_game.cpp:409-412`) | `:881-885` | quick turn (`player.zs:1616`) |
| 5 | `BT_ALTATTACK` | `:839` | `:47` | `+altattack` | `:768` | main-hand alt-fire (`player.zs:474`, `:486`) |
| 6 | `BT_RELOAD` | `:840` | `:48` | `+reload` | `:773` | `Reload` state, **both hands** (`src/playsim/p_pspr.cpp:103`, `:110`) |
| 7 | `BT_ZOOM` | `:841` | `:49` | `+zoom` | `:772` | `Zoom` state, both hands (`p_pspr.cpp:102`, `:109`) |
| 8 | `BT_SPEED` | `:844` | `:52` | `+speed` | `:784` | none in the playsim (`d_event.h:51`); the run choice is made locally (`g_game.cpp:695`) |
| 9 | `BT_STRAFE` | `:845` | `:53` | `+strafe` | `:785` | none in the playsim |
| 10 | `BT_MOVERIGHT` | `:847` | `:55` | `+moveright` | `:786` | none |
| 11 | `BT_MOVELEFT` | `:848` | `:56` | `+moveleft` | `:787` | none |
| 12 | `BT_BACK` | `:849` | `:57` | `+back` | `:790` | none |
| 13 | `BT_FORWARD` | `:850` | `:58` | `+forward` | `:791` | none |
| 14 | `BT_RIGHT` | `:851` | `:59` | `+right` | `:792` | none |
| 15 | `BT_LEFT` | `:852` | `:60` | `+left` | `:793` | none |
| 16 | `BT_LOOKUP` | `:853` | `:61` | `+lookup` | `:789` | none |
| 17 | `BT_LOOKDOWN` | `:854` | `:62` | `+lookdown` | `:788` | none |
| 18 | `BT_MOVEUP` | `:855` | `:63` | `+moveup` | `:795` | none (the motion is in `upmove`) |
| 19 | `BT_MOVEDOWN` | `:856` | `:64` | `+movedown` | `:794` | none |
| — | `BT_SHOWSCORES` = **0** | `:857` | `:65` | `+showscores` | `:796` (ORs in zero) | the bit is gone; the button still works locally (§2.5) |
| 20 | `BT_MAINHANDRELOAD` | `:869` | `:77` | `+mh_reload` | `:774` | `Reload` state, main hand only (`p_pspr.cpp:108`) |
| 21 | `BT_USER1` | `:859` | `:67` | `+user1` | `:779` | `User1` state, both hands (`p_pspr.cpp:104`, `:111`) |
| 22 | `BT_USER2` | `:860` | `:68` | `+user2` | `:780` | `User2` (`p_pspr.cpp:105`, `:112`) |
| 23 | `BT_USER3` | `:861` | `:69` | `+user3` | `:781` | `User3` (`p_pspr.cpp:106`, `:113`) |
| 24 | `BT_USER4` | `:862` | `:70` | `+user4` | `:782` | `User4` (`p_pspr.cpp:107`, `:114`) |
| 25 | `BT_RUN` | `:864` | `:72` | none: set when the effective speed is "run" | `:797` | footstep timing (`player.zs:1866-1868`) |
| 26 | `BT_OFFHANDATTACK` | `:866` | `:74` | `+oh_attack` | `:776` | off-hand fire (`player.zs:473`) |
| 27 | `BT_OFFHANDALTATTACK` | `:867` | `:75` | `+oh_altatk` | `:777` | off-hand alt-fire (`player.zs:474`) |
| 28 | `BT_OFFHANDRELOAD` | `:868` | `:76` | `+oh_reload` | `:775` | `Reload` state, off hand only (`p_pspr.cpp:115`) |
| 29-31 | none | — | — | — | — | not carried by the net code (`d_protocol.cpp:201-223`) |

**Repurposed by the VR layer:** bit 20 (was scores), bits 26, 27, 28 (new).

**Free for a mod, in order of safety:**

1. `BT_USER1`..`BT_USER4`. The engine reads them only when the ready weapon in that hand set the matching
   `WRF_ALLOWUSERn` flag and has a `UserN` state (`p_pspr.cpp:761-777`). Otherwise they are pure data.
2. `BT_ZOOM`, `BT_RELOAD`, `BT_MAINHANDRELOAD`, `BT_OFFHANDRELOAD`. Same rule: read only when the weapon
   allows them.
3. **In VR only (HACK):** `BT_LEFT`, `BT_RIGHT`, `BT_LOOKUP`, `BT_LOOKDOWN`. Their buttons do nothing to the
   view when `IsVR()` (`g_game.cpp:722-739`) but the bits are still set (`:788-789`, `:792-793`), and no VR
   preset binds them (`wadsrc/static/engine/vr/commonbinds.txt:1-41`,
   `wadsrc/static/engine/vr/defbind1.txt:1-10`). On a flat screen the same binds turn the view, and with
   `+strafe` held `+left/+right` strafe even in VR (`g_game.cpp:707-714`). Confirm on device before relying
   on it.

### 2.3 How script reads input

Produced by `grep -n "cmd\b\|buttons\|attackdown\|usedown" player.zs` over the `PlayerInfo` struct
(`player.zs:3040-3136`) and by reading the native field table (`src/playsim/p_user.cpp:1856-1946`).

| ZScript | Declared | Native | Meaning |
|---|---|---|---|
| `PlayerInfo.cmd` (`UserCmd`, writable) | `player.zs:3134` | `p_user.cpp:1940` | this tic's command, **as modified** by the pawn (frozen players lose buttons and moves, `player.zs:1106-1132`) |
| `PlayerInfo.original_cmd` (readonly) | `player.zs:3135` | `p_user.cpp:1941` | the command as sent, copied before `PlayerThink` (`p_user.cpp:1344-1346`) |
| `PlayerInfo.buttons` (readonly) | `player.zs:3048` | `p_user.cpp:1944` | an alias of `cmd.buttons` |
| `PlayerInfo.oldbuttons` | `player.zs:3064` | `p_user.cpp:1871` | last tic's `cmd.buttons`, stored just before the new command is copied in (`g_game.cpp:1387`, `:1397`) |
| `PlayerInfo.original_oldbuttons` | `player.zs:3049` | `p_user.cpp:1856` | last tic's `original_cmd.buttons` (`p_user.cpp:1345`) |
| `PlayerInfo.attackdown` | `player.zs:3061` | `p_user.cpp:1868` | main-hand fire was accepted this tic (`player.zs:583`) |
| `PlayerInfo.ohattackdown` | `player.zs:3062` | `p_user.cpp:1869` | off-hand fire was accepted this tic (`player.zs:584`) |
| `PlayerInfo.usedown` | `player.zs:3063` | `p_user.cpp:1870` | use-key latch |
| `PlayerInfo.WeaponState` | `player.zs:3073` | `src/playsim/d_player.h:380` | `WF_` flags, incl. the per-hand "OK" flags and `WF_TWOHANDSTABILIZED` (`constants.zs:1218-1242`) |
| `PlayerInfo.PlayInVR` (readonly) | `player.zs:3136` | `p_user.cpp:1946` | set by the **local** renderer for the camera's player (`hw_vrmodes.cpp:434-437`) |
| `PlayerInfo.resetDoomYaw` | `player.zs:3060` | `p_user.cpp:1867` | tells the VR layer to re-read the pawn yaw (`player.zs:1344-1353`) |
| `Actor.GetPlayerInput(int inputnum, int ptr = AAPTR_DEFAULT)` | `wadsrc/static/zscript/actors/actor.zs:950` | `src/playsim/p_actionfunctions.cpp:454`; switch at `src/playsim/p_things.cpp:547-576` | ACS-style accessor |
| ACS `GetPlayerInput(player, input)` | — | `src/playsim/p_acs.cpp:4540` | same table |
| `PlayerPawn.CheckWeaponButtons(int hand = 0)` | `player.zs:2861` | `p_pspr.cpp:748-786` | runs the per-hand state-jump table |
| `PlayerPawn.CheckWeaponFire(int hand = 0)` | `player.zs:463-495` | script | per-hand fire test |

`GetPlayerInput` selectors (`constants.zs:806-830`): `INPUT_OLDBUTTONS`, `INPUT_BUTTONS`, `INPUT_PITCH`,
`INPUT_YAW`, `INPUT_ROLL`, `INPUT_FORWARDMOVE`, `INPUT_SIDEMOVE`, `INPUT_UPMOVE` read `original_cmd`
(`p_things.cpp:554-561`); the `MODINPUT_` set reads `cmd` (`p_things.cpp:563-570`).

Weapon-ready flags that open the button table (`constants.zs:199-210`): `WRF_ALLOWRELOAD`,
`WRF_ALLOWZOOM`, `WRF_ALLOWUSER1`..`WRF_ALLOWUSER4`. They become per-hand `WF_` flags in
`GetButtonStateFlags` (`wadsrc/static/zscript/actors/inventory/weapons.zs:443-454`), and the hand is chosen
by which slot the calling weapon is in (`weapons.zs:456-459`).

### 2.4 KEYCONF: every command the parser accepts

Produced by reading the whitelist array `KeyConfCommands` (`c_dispatch.cpp:178-189`) and each command's
`CCMD`. KEYCONF is read line by line, `//` comments stripped, each line run as a console command with
`ParsingKeyConf` set (`src/gamedata/keysections.cpp:161-231`). It runs after the player's ini binds are
loaded (`d_main.cpp:3356` then `:3469`).

| Command | Defined | What it does in KEYCONF |
|---|---|---|
| `alias <name> "<commands>"` | `c_dispatch.cpp:786-838` | creates an **unsafe** alias (`:829-832`): when run, commands marked `UNSAFE_CCMD` are refused (`c_dispatch.cpp:493-502`, `:972-976`). Not saved to the ini (`c_dispatch.h:160-166`; `c_dispatch.cpp:716-723`). |
| `defaultbind <key> <command>` | `c_bind.cpp:634-644` | binds only if the key is unbound **and** the command is not bound to any key (`c_bind.cpp:533-554`). Main bind set only. |
| `addkeysection "<menu title>" <ini name>` | `keysections.cpp:92-126` | opens a section in Options > Customize Controls and loads its saved binds. Ini name is cut to 32 characters (`:104-108`). Exactly two arguments. |
| `addmenukey "<label>" <command>` | `keysections.cpp:128-149` | adds one bindable row to the current section. Needs `addkeysection` first (`:137-141`). |
| `weaponsection <name>` | `src/gamedata/a_weapons.cpp:668-674` | names the ini section used for this mod's weapon slot overrides (`a_weapons.cpp:410-425`). |
| `setslot <slot> [weapons...]` | `a_weapons.cpp:559-613` | stored, then replayed for each player's slot table (`:581-584`, `:746-755`). With `setslotstrict` (default true, `:540`) the slot is cleared first (`:588-591`). |
| `addslotdefault <slot> <weapon>` | `a_weapons.cpp:704-733` | adds a weapon to a slot unless the player already placed it. |
| `addplayerclass <class> [nomenu]` | `keysections.cpp:277-317` | adds a player class to the class list. |
| `clearplayerclasses` | `keysections.cpp:252-273` | clears the class list (all of it with `setslotstrict`, else only the IWAD classes). |

Not accepted, although you may expect them: `bind`, `doublebind`, `mapbind`, `unbind`, `addslot`, `set`,
any CVAR name, `+`/`-` buttons. `addslot` even has a KEYCONF branch in its body (`a_weapons.cpp:646-649`)
but is not in the whitelist, so the branch is dead.

The sections are turned into menu rows once, at menu creation: a blank line, the title, then one
`Control` row per `addmenukey` appended to the `CustomizeControls` menu (`src/menu/doommenu.cpp:1016-1045`,
called at `:1076`). Section binds are saved under `[<game>.<ini name>.Bindings]` and `.DoubleBindings`
(`keysections.cpp:50-66`, `:79-88`).

### 2.5 Action buttons (`+name` / `-name`)

Produced by reading the name table `DoomButtons` (`d_main.cpp:2722-2759`) against the enum
(`src/d_buttons.h:3-42`). These are the only names for which `+x` is an engine button
(`c_dispatch.cpp:243-260`).

| Group | Names (line in `d_main.cpp`) |
|---|---|
| Weapon | `attack` `:2736`, `altattack` `:2741`, `oh_attack` `:2730`, `oh_altatk` `:2750`, `reload` `:2732`, `mh_reload` `:2759`, `oh_reload` `:2743`, `zoom` `:2728`, `user1` `:2737`, `user2` `:2725`, `user3` `:2752`, `user4` `:2735` |
| Act | `use` `:2757`, `jump` `:2726`, `crouch` `:2748`, `speed` `:2756`, `strafe` `:2753` |
| Move | `forward` `:2739`, `back` `:2729`, `moveleft` `:2742`, `moveright` `:2744`, `moveup` `:2758`, `movedown` `:2740` |
| Turn / look | `left` `:2749`, `right` `:2727`, `lookup` `:2751`, `lookdown` `:2733`, `mlook` `:2747`, `klook` `:2738` |
| Local only | `showscores` `:2755` (read by the scoreboard drawer, `src/ct_chat.cpp:238-239`), `am_panleft` `:2724`, `am_panright` `:2745`, `am_panup` `:2746`, `am_pandown` `:2754`, `am_zoomin` `:2731`, `am_zoomout` `:2734` |

### 2.6 Input console commands a bind can run

Produced by `grep -n "^CCMD" src/g_game.cpp` (lines 301-625) plus the event and script commands. "Net"
says how the command reaches the playsim.

| Command | Defined | Net path |
|---|---|---|
| `slot <n> [hand]` | `g_game.cpp:352-385` | picks locally, then `DEM_INVUSE` (`g_game.cpp:904-909`). Synced. |
| `weapnext [hand]`, `weapprev [hand]` | `g_game.cpp:414-445`, `:447-478` | same. Synced. |
| `switchhand <0|1>` | `g_game.cpp:335-350` | calls `PlayerPawn.SwitchWeaponHand` **directly** on the local pawn; no net command is written. See §13. |
| `use <class> [subclass]` | `g_game.cpp:549-559` | `DEM_INVUSE`, handled at `src/d_net.cpp:2362-2390`. Synced. |
| `invuse`, `invuseall`, `invnext`, `invprev`, `invquery`, `select <class>` | `g_game.cpp:525-532`, `:520-523`, `:496-506`, `:508-518`, `:534-545`, `:608-625` | `invuse`/`invuseall` synced; the cursor commands are local |
| `drop <class> [amount]`, `invdrop`, `weapdrop [hand]` | `g_game.cpp:581-592`, `:561-568`, `:570-579` | `DEM_INVDROP`. Synced. |
| `useflechette` | `g_game.cpp:594-606` | `DEM_INVUSE` |
| `centerview`, `crouch`, `land`, `pause`, `turn180` | `g_game.cpp:387-412` | each writes a net command or a ticcmd field. Synced. |
| `netevent <name> [a1] [a2] [a3]` | `src/events.cpp:2433-2456` | `DEM_NETEVENT` (`events.cpp:381-394`; `d_net.cpp:2759-2769`) to `NetworkProcess`. Synced. Level only (`events.cpp:2435-2439`). |
| `event <name> [a1..a3]` | `events.cpp:2414-2431` | local, to `ConsoleProcess` (ui). **Not synced.** |
| `interfaceevent <name> [a1..a3]` | `events.cpp:2395-2412` | local, to `InterfaceProcess` (ui). **Not synced.** |
| `puke <n> [a1..a4]` | `src/console/c_cmds.cpp:491-531` | `DEM_RUNSCRIPT` / `DEM_RUNSCRIPT2` (`d_net.cpp:2569-2577`). Synced. |
| `pukename "<script>" ["always"] [a1..a4]` | `c_cmds.cpp:533-569` | `DEM_RUNNAMEDSCRIPT` (`d_net.cpp:2579-2586`). Synced. |
| `special <name|n> [a1..a5]` | `c_cmds.cpp:571-617` | `DEM_RUNSPECIAL`. Synced. |
| `toggle <cvar>`, `set <cvar> <v>`, `<cvar> <v>` | `src/common/console/c_cvars.cpp:1703`, `:1615`; `c_dispatch.cpp:295-312` | synced only for `user` and `server` CVARs (§6.4) |
| `togglemap` | `src/am_map.cpp:261` | local |
| `openmenu <name>`, `closemenu`, `menu_main` | `menu.cpp:1046`, `:1057`; `doommenu.cpp:1476` | local |
| `wait [tics]` inside a bind or alias | `c_dispatch.cpp:355-386` | delays the rest of the line. Not available in KEYCONF itself (`:360`). |

### 2.7 The bind system

Produced by `grep -n "^CCMD\|^UNSAFE_CCMD\|^CVAR" src/common/console/c_bind.cpp`.

| Thing | Where | Note |
|---|---|---|
| Three bind sets: `Bindings`, `DoubleBindings`, `AutomapBindings` | `c_bind.cpp:159-161` | each is `NUM_KEYS` (0x1C4) strings (`c_bind.h:48-50`; `src/common/console/keydef.h:138`) |
| `bind`, `doublebind`, `mapbind` | `c_bind.cpp:610-623` | console only |
| `unbind`, `undoublebind`, `unmapbind` | `c_bind.cpp:580-602` | console only |
| `unbindall` | `c_bind.cpp:569-572` | unsafe command |
| `defaultbind` | `c_bind.cpp:634-644` | KEYCONF-legal |
| `rebind` | `c_bind.cpp:652-676` | only from inside a bound key |
| `binddefaults`, `controlpreset <0-2>` | `c_bind.cpp:838-841`, `:825-836` | re-reads the preset lumps |
| `cl_defaultconfiguration` (default **1**) | `c_bind.cpp:783` | picks the preset lump (`:786-815`) |
| `cl_custombinds` (default **false**), `cl_custombinds_override` | `c_bind.cpp:53-54` | gate the `DEFBINDS` lump (`:766-776`) |
| Key names | `c_bind.cpp:58-157` | `#123` selects key 123 by number (`:176-180`) |
| Double-click window | `c_bind.cpp:864`, `:876` | 571 ms between two key-downs of the same key |
| Dispatch | `c_bind.cpp:849-917` | key-up only fires for `+` binds (`:898-901`); while chat is open, binds on keys numbered 256 and up (mouse, joystick and controller codes) do not fire (`:903`) |

Preset lumps, read by `C_SetDefaultKeys` (`c_bind.cpp:737-777`):

| `cl_defaultconfiguration` | Lump | Menu label (`wadsrc/static/menudef.txt:524-533`) |
|---|---|---|
| always, when `vr_mode` is OpenVR or OpenXR-mobile (`c_bind.cpp:739-742`) | `engine/vr/commonbinds.txt` | — |
| always, otherwise | `engine/commonbinds.txt` | — |
| 0 | `engine/vr/defbind0.txt` | QZD Pre 1.3.0 |
| **1 (default)** | `engine/vr/defbind1.txt` | QZD Dual Wield |
| 2 | `engine/vr/defbind2.txt` (a comment only) | QZD Classic |
| 3 | `engine/vr/defbind3.txt` | QZD Koopa |
| 4 | `engine/defbinds.txt` | Modern (WASD) |
| 5 | `engine/origbinds.txt` | Classic ZDoom |
| 6 | `engine/leftbinds.txt` | Modern left |

Automap binds are a separate set tried first while the map is up (`am_map.cpp:1457-1479`;
`g_game.cpp:1146-1147`). Menu navigation is not bindable: it is hard-coded (§11.1).

### 2.8 Event hooks and their structs

Produced by reading `wadsrc/static/zscript/events.zs:147-229` and
`wadsrc/static/zscript/engine/inputevents.zs:1-250` in full.

| Hook / call | Declared | Scope | Fed by |
|---|---|---|---|
| `StaticEventHandler.InputProcess(InputEvent e)` returns bool | `events.zs:194` | ui | every non-GUI event, before binds (`g_game.cpp:1091-1092`; `events.cpp:953-963`) |
| `StaticEventHandler.UiProcess(UiEvent e)` returns bool | `events.zs:193` | ui | GUI events only, and only when `IsUiProcessor` is true (`events.cpp:938-951`) |
| `StaticEventHandler.IsUiProcessor`, `RequireMouse` | `events.zs:217`, `:219` | — | read at `events.cpp:924`, `:946` |
| `StaticEventHandler.UiTick()`, `PostUiTick()` | `events.zs:195-196` | ui | once per tic |
| `StaticEventHandler.NetworkProcess(ConsoleEvent e)` | `events.zs:201` | play | `DEM_NETEVENT` (`events.cpp:2321-2340`) |
| `StaticEventHandler.ConsoleProcess(ConsoleEvent e)` | `events.zs:199` | ui | `event` command (`events.cpp:2301-2318`) |
| `StaticEventHandler.InterfaceProcess(ConsoleEvent e)` | `events.zs:200` | ui | `interfaceevent`, `SendInterfaceEvent` (`events.cpp:2281-2298`) |
| `StaticEventHandler.NetworkCommandProcess(NetworkCommand cmd)` | `events.zs:202` (`version("4.12")`) | play | `DEM_ZSC_CMD` (`d_net.cpp:2775-2791`) |
| `EventHandler.SendNetworkEvent(String name, int arg1 = 0, int arg2 = 0, int arg3 = 0)` | `events.zs:225` | clearscope | `events.cpp:1660-1670` |
| `EventHandler.SendNetworkCommand(Name cmd, ...)`, `SendNetworkBuffer(Name cmd, NetworkBuffer buffer)` | `events.zs:226-227` (`version("4.12")`) | clearscope | `events.cpp:1641-1649` |
| `EventHandler.SendInterfaceEvent(int playerNum, string name, ...)` | `events.zs:228` | clearscope | `events.cpp:1672` |
| `ConsoleEvent`: `Player`, `Name`, `Args[3]`, `IsManual` | `events.zs:121-131` | — | `IsManual` is true when typed or bound as `netevent`, false from `SendNetworkEvent` (`events.cpp:2454`, `:1669`) |

**`InputEvent`** (`inputevents.zs:85-250`). Filled at `src/common/engine/d_event.cpp:188-213`.

| Member | Line | Meaning |
|---|---|---|
| `Type` | `:242` | `Type_None` `:89`, `Type_KeyDown` `:90`, `Type_KeyUp` `:91`, `Type_Mouse` `:92`, `Type_GUI` `:93` (unused), `Type_DeviceChange` `:94` |
| `KeyScan` | `:244` | the engine key code (`d_event.cpp:202`) |
| `KeyString`, `KeyChar` | `:245-246` | `KeyChar` is the event's second data word (`d_event.cpp:203`) |
| `MouseX`, `MouseY` | `:248-249` | movement deltas for `Type_Mouse` (`d_event.cpp:206-208`) |

`EDoomInputKeys`, every constant with its line:

| Group | Constants (`inputevents.zs` line) |
|---|---|
| Keyboard | `Key_Pause` `:100`, `Key_RightArrow` `:101`, `Key_LeftArrow` `:102`, `Key_UpArrow` `:103`, `Key_DownArrow` `:104`, `Key_Escape` `:105`, `Key_Enter` `:106`, `Key_Space` `:107`, `Key_Tab` `:108`, `Key_F1`..`Key_F12` `:109-120`, `Key_Grave` `:121`, `KEY_kpad_1`..`KEY_kpad_0` `:123-132`, `KEY_kpad_Minus` `:133`, `KEY_kpad_Plus` `:134`, `KEY_kpad_Period` `:135`, `Key_Backspace` `:138`, `Key_Equals` `:140`, `Key_Minus` `:141`, `Key_LShift` `:143`, `Key_LCtrl` `:144`, `Key_LAlt` `:145`, `Key_RShift` `:147`, `Key_RCtrl` `:148`, `Key_RAlt` `:149`, `Key_Ins` `:151`, `Key_Del` `:152`, `Key_End` `:153`, `Key_Home` `:154`, `Key_PgUp` `:155`, `Key_PgDn` `:156`, `KEY_VOLUMEDOWN` `:158`, `KEY_VOLUMEUP` `:159` |
| Mouse buttons | `Key_Mouse1`..`Key_Mouse8` `:161-168` (0x100-0x107) |
| Joystick buttons | `Key_FirstJoyButton` `:170`, `Key_Joy1`..`Key_Joy8` `:171-178`, `Key_LastJoyButton` `:179` |
| POV hats | `Key_JoyPOV1_Up` `:180`, `_Right` `:181`, `_Down` `:182`, `_Left` `:183`, `Key_JoyPOV2_Up` `:184`, `Key_JoyPOV3_Up` `:185`, `Key_JoyPOV4_Up` `:186` |
| Mouse wheel | `Key_MWheelUp` `:188`, `Key_MWheelDown` `:189`, `Key_MWheelRight` `:190`, `Key_MWheelLeft` `:191` |
| Axis-as-button | `Key_JoyAxis1Plus` `:193` through `Key_JoyAxis8Minus` `:208` (one per line, Plus then Minus), `Num_JoyAxisButtons` `:209` |
| Gamepad sticks | `Key_Pad_LThumb_Right` `:211`, `_Left` `:212`, `_Down` `:213`, `_Up` `:214`, `Key_Pad_RThumb_Right` `:216`, `_Left` `:217`, `_Down` `:218`, `_Up` `:219` |
| Gamepad buttons | `Key_Pad_DPad_Up` `:221`, `_Down` `:222`, `_Left` `:223`, `_Right` `:224`, `Key_Pad_Start` `:225`, `Key_Pad_Back` `:226`, `Key_Pad_LThumb` `:227`, `Key_Pad_RThumb` `:228`, `Key_Pad_LShoulder` `:229`, `Key_Pad_RShoulder` `:230`, `Key_Pad_LTrigger` `:231`, `Key_Pad_RTrigger` `:232`, `Key_Pad_A` `:233`, `Key_Pad_B` `:234`, `Key_Pad_X` `:235`, `Key_Pad_Y` `:236`, `Num_Keys` `:238` |

Any other keyboard key is still delivered; compare `KeyScan` with the number. The script enum folds the
right-hand modifiers onto the left ones (`:147-149`), but the engine codes differ (`keydef.h:45-47`), so
`Key_RShift` will not match a real right-shift event.

**`UiEvent`** (`inputevents.zs:1-83`). Filled at `d_event.cpp:215-253`.

| Member | Line | Values |
|---|---|---|
| `Type` (`EGUIEvent`) | `:72` | `Type_None` `:6`, `Type_KeyDown` `:7`, `Type_KeyRepeat` `:8`, `Type_KeyUp` `:9`, `Type_Char` `:10`, `Type_FirstMouseEvent` `:11`, `Type_MouseMove` `:12`, `Type_LButtonDown` `:13`, `Type_LButtonUp` `:14`, `Type_LButtonClick` `:15`, `Type_MButtonDown` `:16`, `Type_MButtonUp` `:17`, `Type_MButtonClick` `:18`, `Type_RButtonDown` `:19`, `Type_RButtonUp` `:20`, `Type_RButtonClick` `:21`, `Type_WheelUp` `:22`, `Type_WheelDown` `:23`, `Type_WheelRight` `:24`, `Type_WheelLeft` `:25`, `Type_BackButtonDown` `:26`, `Type_BackButtonUp` `:27`, `Type_FwdButtonDown` `:28`, `Type_FwdButtonUp` `:29`, `Type_LastMouseEvent` `:30` |
| `KeyString`, `KeyChar` | `:74-75` | for key events `KeyChar` is an `ESpecialGUIKeys` value or an ASCII code |
| `ESpecialGUIKeys` | `:34-69` | `Key_PgDn` `:36`, `Key_PgUp` `:37`, `Key_Home` `:38`, `Key_End` `:39`, `Key_Left` `:40`, `Key_Right` `:41`, `Key_Alert` `:42`, `Key_Backspace` `:43`, `Key_Tab` `:44`, `Key_LineFeed`/`Key_Down` `:45-46`, `Key_VTab`/`Key_Up` `:47-48`, `Key_FormFeed` `:49`, `Key_Return` `:50`, `Key_F1`..`Key_F12` `:51-62`, `Key_Del` `:63`, `Key_Escape` `:64`, `Key_Free1` `:65`, `Key_Free2` `:66`, `Key_Back` `:67`, `Key_CEscape` `:68` |
| `MouseX`, `MouseY` | `:77-78` | |
| `IsShift`, `IsCtrl`, `IsAlt` | `:80-82` | |

### 2.9 Bind and joystick structs exposed to script

Produced by `grep -rn "KeyBindings\|JoystickConfig" wadsrc/static/zscript`.

| ZScript | Declared | Limit |
|---|---|---|
| Globals `Bindings`, `AutomapBindings`, `DoubleBindings` | `wadsrc/static/zscript/engine/base.zs:199-201` | |
| `KeyBindings.GetKeysForCommand(String cmd)` returns two key codes | `wadsrc/static/zscript/engine/ui/menu/menu.zs:41` | read-only, safe anywhere |
| `KeyBindings.GetAllKeysForCommand(out array<int> list, String cmd)` | `menu.zs:42` | read-only |
| `KeyBindings.GetBinding(int key)` | `menu.zs:43` | read-only |
| `KeyBindings.NameKeys(int k1, int k2)`, `NameAllKeys(array<int> list, bool colors = true)` | `menu.zs:38-39` | key code to display name |
| `KeyBindings.SetBind(int key, String cmd)` | `menu.zs:45` | **fatal error outside menu code** (`src/common/scripting/interface/vmnatives.cpp:1083-1097`) |
| `KeyBindings.UnbindACommand(String str)` | `menu.zs:46` | same guard (`vmnatives.cpp:1146-1152`) |
| `JoystickConfig` | `menu.zs:57-94` | sensitivity, per-axis scale, dead zone and mapping; name and axis count. **No function returns an axis value.** |

### 2.10 VR control cvars

Produced by reading the definitions in `hw_vrmodes.cpp:84-164` and grepping each name across the engine's
`src/` and `wadsrc/` and the wrapper's `QzDoom` folder. "Read on Quest" lists every consumer on that
build outside menus and config.

| Cvar | Default | Defined | Meaning | Read on Quest |
|---|---|---|---|---|
| `vr_control_scheme` | 0 | `hw_vrmodes.cpp:96-99` | 0 right-handed, 10 left-handed A, 11 left-handed B (`menudef.txt:2775-2780`) | `QzDoom_OpenXR.cpp:401-416`; `VrInputDefault.cpp:83-94`. Also picks the weapon hand in the playsim (`src/playsim/p_map.cpp:4766`, `:5694`; `src/playsim/p_mobj.cpp:7552`) |
| `vr_switch_sticks` | false | `hw_vrmodes.cpp:116` | swap turn and move sticks | `VrInputDefault.cpp:58-71` |
| `vr_secondary_button_mappings` | true | `hw_vrmodes.cpp:118` | dominant grip as shift key | `VrInputDefault.cpp:52-55` |
| `vr_two_handed_weapons` | true | `hw_vrmodes.cpp:119` | off-hand grip stabilises the weapon | `VrInputDefault.cpp:131-142`, `:480-483` |
| `vr_move_use_offhand` | false | `hw_vrmodes.cpp:104` | move relative to the off hand | `VrInputDefault.cpp:197-201` |
| `vr_teleport` | false | `hw_vrmodes.cpp:105` | teleport locomotion | `VrInputDefault.cpp:230-237`; `g_game.cpp:835`, `:844`; `hw_openxrdevice.cpp:612-652` |
| `vr_snapTurn` | 45.0 | `hw_vrmodes.cpp:115` | turn step or smooth rate | `VrInputDefault.cpp:268-295`, `:323-331` |
| `vr_move_speed`, `vr_run_multiplier`, `vr_walk_multiplier` | 19, 1.0, 1.0 | `hw_vrmodes.cpp:153-164` | stick-to-ticcmd scale | `g_game.cpp:279-293` |
| `vr_joy_mode` | 1 | `hw_vrmodes.cpp:100-103` | PC only: mapping style | not read on Quest (§9.3). PC: `gl_openvr.cpp:1870-1871`, `:2483-2487`; menu row only under `ifOption(OpenVR)` (`menudef.txt:2933-2936`) |
| `vr_use_alternate_mapping` | false | `hw_vrmodes.cpp:117` | none | declared `extern` at `gl_openvr.cpp:221`; read nowhere in either repository |

The PC OpenVR port reads the same cvars at `gl_openvr.cpp:1631-1651`, `:1717-1728`, `:1772-1776`,
`:1790-1797`, `:1826-1851`, `:1889-1897`, `:2091-2094`, `:2557-2610`, `:2656-2670`.

---

## 3. Reading the ticcmd (EXISTS, cost S)

**What it does.** Every player's command for the tic is in `players[n].cmd` before any actor ticks
(`g_game.cpp:1376-1397`). It is identical on every machine and in demos. This is the cheapest and safest
input a mod has.

**Minimal example.** An item the player carries, reading a held button and both edges. `DoEffect` is
`wadsrc/static/zscript/actors/inventory/inventory.zs:982`.

```
class RSAbilityButton : Inventory
{
    override void DoEffect()
    {
        let p = Owner.player;
        if (p == null) return;

        uint now = p.cmd.buttons;      // player.zs:3134, :4
        uint was = p.oldbuttons;       // player.zs:3064

        if ((now & BT_USER1) && !(was & BT_USER1))  { /* pressed this tic  */ }
        if (!(now & BT_USER1) && (was & BT_USER1))  { /* released this tic */ }
        if (now & BT_OFFHANDATTACK)                 { /* off-hand trigger bind is held */ }

        int fwd  = p.cmd.forwardmove;  // multiples of 256
        int side = p.cmd.sidemove;
    }
}
```

**Gotchas.**

- **`cmd` is the modified copy.** A frozen player has `cmd.buttons` cleared or cut to `BT_USE` and the
  moves zeroed (`player.zs:1106-1132`), and a melee lunge overwrites yaw and forwardmove
  (`player.zs:1753-1757`). To see what the player really pressed, read `original_cmd` and
  `original_oldbuttons` (`p_user.cpp:1344-1346`).
- **`oldbuttons` starts as all ones** on (re)spawn (`g_game.cpp:1552-1554`; `p_user.cpp:1830-1831`), so a
  button held through a respawn does not fire a false "pressed" edge.
- **`cmd` is writable from play scope** (`player.zs:3134` is not `readonly`). The engine itself edits it.
  A `PlayerThink` override can inject or mask bits for the rest of the tic. `oldbuttons` next tic will
  hold your edited value (`g_game.cpp:1387`).
- **`BT_USERn` is shared with weapons.** If the weapon in either hand calls `A_WeaponReady` with
  `WRF_ALLOWUSERn` and has the state, the press also jumps that weapon (§4). Pick bits your own weapons do
  not use, and accept that another mod's weapon may.
- **No VR preset binds `+user1`..`+user4`** (`vr/commonbinds.txt:1-41`, `vr/defbind0.txt:1-45`,
  `vr/defbind1.txt:1-10`, `vr/defbind3.txt:1-84`). The player must bind them in Options > Customize
  Controls > Weapons, where the rows exist (`menudef.txt:799-802`). Tell the player in your README.
- **`BT_SPEED` is the key; `BT_RUN` is the result.** With always-run on, `BT_RUN` is set while `BT_SPEED`
  is clear (`g_game.cpp:695`, `:784`, `:797`).
- **`PlayInVR` is local.** It is written by the renderer for the local camera's player
  (`hw_vrmodes.cpp:434-437`). Do not branch play logic on another player's `PlayInVR` in a netgame.

---

## 4. Per-hand weapon buttons (EXISTS, cost S)

**What it does.** After the fire checks, the pawn runs a 14-row table once for each hand
(`player.zs:587-588`; table `p_pspr.cpp:100-116`). A row fires when the hand matches, the hand's weapon
set the matching "OK" flag this tic, and the button bit is down; the first row that finds its state wins
(`p_pspr.cpp:761-777`).

| Button | Main hand state | Off hand state |
|---|---|---|
| `+zoom` | `Zoom` | `Zoom` |
| `+reload` | `Reload` | `Reload` |
| `+mh_reload` | `Reload` | — |
| `+oh_reload` | — | `Reload` |
| `+user1`..`+user4` | `User1`..`User4` | `User1`..`User4` |

**Minimal example.**

```
class RSBlaster : Weapon
{
    States
    {
    Ready:
        RSBL A 1 A_WeaponReady(WRF_ALLOWRELOAD | WRF_ALLOWUSER1);   // constants.zs:204, :207
        Loop;
    Reload:     // +reload (either hand), or +mh_reload / +oh_reload for the hand it is in
        RSBL B 12;
        Goto Ready;
    User1:      // +user1
        RSBL C 6;
        Goto Ready;
    // Select, Deselect, Fire omitted
    }
}
```

The same class works in either hand: `A_WeaponReady` picks the hand from where the weapon sits
(`weapons.zs:456-466`).

**Gotchas.**

- **One press, two weapons.** `+reload`, `+zoom` and `+userN` are tested for both hands. Holding two
  weapons that both allow `User1` jumps both. Only the reload has per-hand bits.
- **Off-hand buttons are dead while two-hand stabilised.** With `WF_TWOHANDSTABILIZED` set the off-hand
  table, fire and ready code all return early (`p_pspr.cpp:755-758`; `player.zs:393`, `:426`;
  `weapons.zs:415-418`).
- **It is a held test, not an edge test.** The row fires every tic the bit is down and the flag is set
  (`p_pspr.cpp:763-765`). Leave `Ready` for a few tics in the state, as above, or it re-enters.
- **Off-hand no-autofire reads the main hand's latch.** `CheckWeaponFire(hand)` tests
  `player.attackdown` for both hands (`player.zs:480`, `:488`), and the main hand's result is stored
  before the off-hand call (`player.zs:583-584`). By source reading, an off-hand `+NOAUTOFIRE` weapon is
  fully automatic: it is not held off by its own previous shot, and it is held off only on a tic where
  the main hand starts a shot from its ready state (`player.zs:478-484`), not while the main hand is
  mid-animation or refiring through `A_ReFire` (`stateprovider.zs:501`). The main hand's own latch is
  cleared by a blocked tic, so a main-hand `+NOAUTOFIRE` weapon refires after one blocked tic. Confirm
  on device. (Corrected 2026-12-08; see 28_GAMEPLAY_CLASSES, Conflicts.)

---

## 5. KEYCONF: custom actions, menu rows, default binds (EXISTS, cost S)

### 5.1 A custom action with its own Controls row

```
// KEYCONF
addkeysection "RS Arcade" RSArcade
addmenukey "Grab (hold)" +rs_grab
addmenukey "Smart bomb"  rs_bomb

alias +rs_grab "netevent rs_grab 1"
alias -rs_grab "netevent rs_grab 0"
alias rs_bomb  "use RSBombTrigger"
```

How it runs, by source reading: the player binds a key to `+rs_grab` in the menu. Key-down runs the text
`+rs_grab`. No engine button has that name, so the lookup falls through to the command table and finds
the alias (`c_dispatch.cpp:242-267`). Key-up runs `-rs_grab` because the bind starts with `+`
(`c_bind.cpp:898-910`).

### 5.2 Rules of the format

- One command per line; `;` separates commands on a line unless inside quotes
  (`c_dispatch.cpp:331-349`). `//` starts a comment outside quotes (`keysections.cpp:193-220`).
- A `%` anywhere in an alias body turns on argument substitution (`c_dispatch.cpp:956`, used at `:921-924`). Do not put a
  literal `%` in an alias.
- An alias cannot call itself (`c_dispatch.cpp:911-915`).
- KEYCONF aliases run in the unsafe context (`c_dispatch.cpp:972-976`). `netevent`, `use`, `pukename`,
  `toggle`, `set`, `openmenu` are ordinary commands and are allowed. The refused list is the
  `UNSAFE_CCMD` set, for example `exec`, `unbindall`, `save`, `load`, `screenshot`
  (`src/common/console/c_enginecmds.cpp:94`; `c_bind.cpp:569`; `c_cmds.cpp:658`, `:702`;
  `src/m_misc.cpp:675`).
- An unsafe alias that changes a **non-mod** cvar marks it unsafe (`c_cvars.cpp:1029-1035`, `:1601`); the
  value takes effect but the "safe value" kept for the ini is not updated (`c_cvars.cpp:271-274`). Mod
  CVARs from CVARINFO are exempt (`c_cvars.cpp:1031`).
- `addkeysection` looks for an existing section by comparing stored **titles** with the new **ini name**
  (`keysections.cpp:110-117`). To reopen a section from a second lump, make the title and the ini name the
  same word. Otherwise a second section is created.

### 5.3 Default binds

`defaultbind <key> <command>` is the only bind command KEYCONF may run. It is polite: it does nothing if
the key already has a bind, or if the command is already on any key (`c_bind.cpp:540-551`). It runs after
the player's saved binds are loaded (`d_main.cpp:3356`, `:3469`), so it never overrides a choice.

For a keyboard this is enough (`defaultbind g +rs_grab`). For a VR controller almost every key code the
controller produces is already bound by the presets (§9.4). The honest design is: ship menu rows, ship one
or two `defaultbind`s on the few free controller codes, and document the binding step.

The `DEFBINDS` lump is not a usable route. It is read only if the player turned on `cl_custombinds`
(default false, `c_bind.cpp:53`, `:766`), a mod's copy never replaces an existing bind
(`c_bind.cpp:771-772`; `c_bind.h:64-68`), and it is read at startup before the ini binds replace whole
sections (`src/gameconfigfile.cpp:821-835`).

### 5.4 What a mod cannot rebind

- It cannot replace the preset lumps. A mod file that supplies `engine/vr/commonbinds.txt` or
  `engine/commonbinds.txt` is a fatal error (`c_bind.cpp:746-752`), and the per-preset lump is read only
  from the base game files (`c_bind.cpp:758-762`).
- It cannot call `bind`, `unbind`, `doublebind` or `mapbind` from KEYCONF (§2.4).
- It cannot call `SetBind` or `UnbindACommand` from play or ui code (§2.9). Inside a menu class it can,
  which is how the stock Controls rows work
  (`wadsrc/static/zscript/engine/ui/menu/optionmenuitems.zs:572-585`).
- It can add `Control`, `DoubleControl` and `MapControl` rows to its own MENUDEF menus for any command
  string (`optionmenuitems.zs:609-634`). It cannot replace the stock `CustomizeControls` menu, which is
  `protected` (`menudef.txt:535`); a mod's same-named option menu is appended to it instead
  (`src/common/menu/menudef.cpp:720-728`).

---

## 6. From a console command into play code: the four synced routes

A bind or alias runs on one machine. Play code must run identically on all of them. These are the routes
that cross that line.

### 6.1 `netevent` to `NetworkProcess` (BUILDABLE, cost S)

```
class RSInputHandler : EventHandler
{
    override void NetworkProcess(ConsoleEvent e)      // events.zs:201
    {
        if (e.Player < 0) return;
        let pmo = players[e.Player].mo;               // doombase.zs:22
        if (pmo == null) return;

        if (e.Name ~== "rs_grab")
        {
            bool held = e.Args[0] != 0;
            // play-scope work here: set a field on pmo or on an item it carries
        }
    }
}
```

Register the handler in MAPINFO with `AddEventHandlers` inside `GameInfo` (`src/gamedata/gi.cpp:395`).

- Three int arguments (`events.cpp:2449-2452`). The name travels as a string on every press
  (`events.cpp:386-392`); keep names short.
- It only sends while a level is running (`events.cpp:2435-2439`).
- **Anyone can type it.** `e.IsManual` is true for the console command and for binds, so it cannot tell a
  bind from typing (`events.cpp:2454`). Validate in `NetworkProcess`: range-check arguments and re-check
  that the action is allowed for `e.Player` now.
- Net commands for a tic are run before that tic's ticcmd is copied into the player
  (`g_game.cpp:1379-1397`), so a `netevent` and a button that left the same machine in the same tic are
  both visible to actors in that tic.

### 6.2 `use <item>` to `Inventory.Use` (EXISTS, cost S)

`use RSBombTrigger` looks the item up in the **local** pawn's inventory and sends its id
(`g_game.cpp:549-559`, `:904-909`). Every machine then runs `UseInventory` on that item
(`d_net.cpp:2362-2390`), which calls the item's `Use(false)` (`wadsrc/static/zscript/actors/inventory_util.zs:257-280`;
`inventory.zs:1181`). A `CustomInventory` runs its `Use` state chain
(`wadsrc/static/zscript/actors/inventory/stateprovider.zs:561-564`).

- The player must own the item. Give it at spawn.
- Returning true consumes one unit (`inventory_util.zs:270-279`). Return false to keep it, as weapons do
  (`weapons.zs:603-604`).
- Refused while dead (`d_net.cpp:2370-2371`), totally frozen or time-frozen
  (`wadsrc/static/zscript/actors/player/player_inventory.zs:219-227`).
- No arguments and no key-up. One action per item class.

### 6.3 `pukename` to ACS (EXISTS, cost S)

`alias rs_dash "pukename RSDash 1"`. Up to four int arguments (`c_cmds.cpp:545-559`). In a netgame without
`sv_cheats` the script must be declared `NET` or the call is refused with a message
(`p_acs.cpp:10554-10566`). ACS can read the full command with `GetPlayerInput`
(`p_acs.cpp:4540`; selectors `constants.zs:806-830`).

### 6.4 A `user` CVAR (EXISTS, cost S)

For toggles and modes. Declare `user bool rs_autograb = false;` in CVARINFO (the `user` flag is parsed at
`d_main.cpp:1698-1701`). The player binds `toggle rs_autograb`, or you add an `Option` row. Play code reads
the player's own copy with `CVar.GetCVar(name, player)` (`wadsrc/static/zscript/doombase.zs:82`;
`base.zs:698-700`). User-info changes are sent to all peers (`src/d_netinfo.cpp:574`; `d_net.cpp:2266`).

Do not read a plain (non-`user`, non-`server`) CVAR from play code in a netgame: each machine has its own
value.

### 6.5 Routes that are **not** synced

- `event` and `interfaceevent` reach only ui-scope hooks on the local machine (§2.6).
- `switchhand` calls a play function on the local pawn with no net command (`g_game.cpp:335-350`).
  Single player only, by source reading.
- A ui-scope hook (`InputProcess`, `UiProcess`, menus) cannot write play data; the compiler rejects it.
  It must send a net event.

---

## 7. `InputProcess` and `UiProcess`

### 7.1 `InputProcess`: raw keys before binds (EXISTS, cost S)

**Order of an event**, by source reading: posted with `D_PostEvent` (`d_event.cpp:155-167`); drained in
`D_ProcessEvents` once per tic before the ticcmd is built (`d_net.cpp:1003-1008`); offered to the console,
then the menu (`d_event.cpp:95-98`); then `G_Responder`, whose first act is the event handlers
(`g_game.cpp:1091-1092`); then chat, status bar, automap, and last the bind table
(`g_game.cpp:1139-1154`). Handlers are walked newest-registered first, level handlers before static ones
(`events.cpp:954-965`). Returning true stops everything after it, including the bind.

```
class RSKeyTap : EventHandler
{
    override bool InputProcess(InputEvent e)          // events.zs:194, ui scope
    {
        if (e.Type != InputEvent.Type_KeyDown && e.Type != InputEvent.Type_KeyUp)
            return false;

        // Ask the bind table which keys the player gave our action,
        // instead of hard-coding a key code.
        int k1, k2;
        [k1, k2] = Bindings.GetKeysForCommand("+rs_grab");   // menu.zs:41; base.zs:199
        if (e.KeyScan == k1 || e.KeyScan == k2)
        {
            // local, instant feedback only (sound, HUD flash); the alias sends the netevent
        }
        return false;                                  // never eat only one half of a press
    }
}
```

**What it is good for.**

- Instant local feedback, one frame ahead of the playsim.
- Chords and timing the bind system cannot express (hold A then press B).
- Reading mouse movement on a flat screen (`Type_Mouse`; mouse events reach the handlers through
  `src/d_main.cpp:2816-2820`).
- Watching a physical VR button regardless of what the player bound to it (§9).

**Gotchas.**

- **It does not run while a menu or the console has focus** (`d_event.cpp:95-98`).
- **If you return true for key-down you must return true for key-up of the same key**, or an engine `+`
  button bound to it stays pressed until the next menu open.
- **A handler with `IsUiProcessor` set gets no `InputProcess` calls** (`events.cpp:957-958`).
- **Key codes are raw.** `KeyScan` is the engine key number (`d_event.cpp:202`). For VR controllers the
  number depends on three player cvars (§9.3).
- It is ui scope. To affect play, call `EventHandler.SendNetworkEvent` (`events.zs:225`).

### 7.2 Do VR controller buttons arrive in `InputProcess`? Yes, on both builds

**Quest (the main target), by source reading.** Once per rendered frame the engine's VR mode calls the
native frame setup (`hw_openxrdevice.cpp:521-525`), which polls the controllers and runs the input mapper
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1998-1999`;
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:397-417`). The mapper,
`HandleInput_Default`, reports every control by calling the engine's own `Joy_GenerateButtonEvents`
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:39`, `:311-564`;
`QuestZDoom:Projects/Android/jni/QzDoom/VrInputCommon.cpp:32-37`). That function posts
`EV_KeyDown`/`EV_KeyUp` with the key code in `data1` (`m_joy.cpp:328-345`). From there the event is
indistinguishable from a keyboard key and takes the path in §7.1.

This is the **only** source of input events on Quest. The engine-side Android event pump is empty
(`src/posix/nosdl/i_input.cpp:50-60`), and the Java activity has no key, touch or motion handlers (search
of `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java` for `KeyEvent`, `MotionEvent`, `dispatch`,
`onKey`, `onTouch`: no hits). A Bluetooth keyboard or gamepad does nothing, and the console cannot be
typed into.

**PC OpenVR.** Same design: `gl_openvr.cpp:1877-2266` calls the same function, and the legacy mode
(`vr_joy_mode` 0) does it through `HandleControllerState` (`gl_openvr.cpp:1570-1607`).

### 7.3 `UiProcess`: GUI events (desktop only; never a VR controller route)

`UiProcess` only sees `EV_GUI_Event` events, and only if the handler set `IsUiProcessor`
(`events.cpp:938-951`). While any such handler exists the engine asks the platform for GUI capture
(`d_main.cpp:2804-2806`), which on a desktop turns keyboard keys into GUI events (so binds stop), and
game mouse input is blocked (`events.cpp:929-933`).

**On Quest no GUI event is ever generated.** The native layer posts only through
`Joy_GenerateButtonEvents` (search of `QuestZDoom:Projects/Android/jni/QzDoom/*.cpp` for `D_PostEvent` and
`EV_GUI`: no hits; the only `Joy_GenerateButtonEvents` users are `VrInputDefault.cpp` and
`VrInputCommon.cpp:36`), and the engine's capture hook is an empty function
(`src/posix/nosdl/i_input.cpp:34-36`). So a `UiProcess` handler receives nothing on Quest, and setting
`IsUiProcessor` only costs that handler its `InputProcess` calls (`events.cpp:957-958`). On PC OpenVR, GUI
events come from the controller only in `vr_joy_mode` 0 while an engine menu is open
(`gl_openvr.cpp:1555-1569`).

**For a VR-usable in-world UI, read keys in `InputProcess` from a handler that is not a UI processor, or
build a real menu class (§11.1).**

---

## 8. Analogue values: sticks, yaw, pitch

### 8.1 What the move stick writes

**Quest.** The move ("secondary") stick is read as a 2D vector
(`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:494-500`). `HandleInput_Default` shapes it:

1. Its length goes through `nonLinearFilter`: a 0.1 dead zone, then rescale, then a power of 2.2
   (`VrInputDefault.cpp:241-245`; `hw_vrmodes.cpp:480-500`). Half stick gives about 0.17 of full speed.
2. If `|x| + |y|` is 0.05 or less both are zeroed (`VrInputDefault.cpp:248-250`).
3. With `vr_move_use_offhand` on, the vector is rotated by the off-hand controller's yaw relative to the
   headset (`VrInputDefault.cpp:197-201`, `:253-257`).
4. The result is stored as `remote_movementSideways` / `remote_movementForward`
   (`VrInputDefault.cpp:256-257`) and handed to the engine by `VR_GetMove`
   (`QzDoom_OpenXR.cpp:210-217`).

The engine multiplies each by `sidemove[speed]` / `forwardmove[speed]` and adds it to the ticcmd
(`g_game.cpp:834-843`). Keyboard move buttons are ignored for motion in VR (`g_game.cpp:755-764`), and with
`vr_teleport` on both values are forced to 0 (`g_game.cpp:844-847`).

So on Quest **`cmd.forwardmove` and `cmd.sidemove` are a true analogue read of the move stick**, in steps
of 256, on a 2.2-power curve, up to `forwardmove[speed] * 256` (§2.1). Things a mod must know:

- **The values are already rotated when `vr_move_use_offhand` is on.** They are then "forward relative to
  where the off hand points", not raw stick axes. A steering-wheel or throttle design that wants raw stick
  axes must tell the player to turn that option off, or read the cvar and warn.
- **The stick is only sampled while no menu is active** (`VrInputDefault.cpp:121`;
  `src/common/menu/menu.cpp:465-468`). The last values stay in place while a menu is open.
- **The maximum depends on `vr_move_speed`, the run state and `turbo`.** To normalise, divide by the
  largest value you have seen.
- The engine block that would add a thrust-angle offset on this build is compiled out
  (`hw_openxrdevice.cpp:653-664`), so on Quest `Thrust(speed, angle)` is not rotated behind your back.

**PC OpenVR.** The controller is registered as a joystick device whose off-hand stick maps to the Side and
Forward game axes with a 0.25 dead zone and no curve (`src/win32/i_openVR.cpp:17`, `:54-64`, `:96-101`,
`:107-121`; `src/common/platform/win32/i_input.cpp:634-652`; `g_game.cpp:802`, `:825-826`). Move-by-off-hand
is done differently there: the stick values are left alone and the native `Thrust` adds
`ThrustAngleOffset` (`src/playsim/actor.h:1283`, `:1607-1609`; `gl_openvr.cpp:2603-2610`), which also
rotates any `Thrust(speed, angle)` a mod calls on that pawn.

### 8.2 What the turn stick writes

Nothing of its own, on either build. On Quest the turn ("primary") stick's X goes into a `snapTurn`
accumulator while no menu is active and the dominant grip is not held (`VrInputDefault.cpp:263-303`).
`VR_GetMove` returns headset yaw plus `snapTurn` (`QzDoom_OpenXR.cpp:218`), and the engine feeds the
frame-to-frame change to `G_AddViewAngle` (`hw_openxrdevice.cpp:702-716`). `cmd.yaw` is therefore head turn
plus stick turn, summed. **A mod cannot separate them in the normal view.**

**Cinema mode is the one exception (HACK).** The Quest build has a console command `cinemamode`
(`hw_openxrdevice.cpp:776-790`), an ordinary command that a bind or a KEYCONF alias can run. While it is
on, the turn stick stops feeding `snapTurn` (`VrInputDefault.cpp:263`); instead the primary stick's X and Y
are added, times 3 per rendered frame past a 0.1 dead zone and only while the dominant grip is not held,
to `cinemamodeYaw` / `cinemamodePitch` (`VrInputDefault.cpp:109-118`), and `VR_GetMove` returns those two
in place of the headset angles (`QzDoom_OpenXR.cpp:218-219`). So in cinema mode `cmd.yaw` and `cmd.pitch`
carry the primary stick alone, frame-rate dependent, and the head no longer turns the view
(`hw_openxrdevice.cpp:735-742`). The player can bind the command in Options > Customize Controls > Other
(`menudef.txt:908`); no preset lump binds it. So a player can be in this mode without the mod asking,
and a mod that reads `cmd.yaw` as "where the head looks" is wrong while it is on. What the player sees in
that mode is not settled; do not build on it without a device test.

`vr_snapTurn` decides the feel (`VrInputDefault.cpp:268-295`):

| `vr_snapTurn` | Behaviour |
|---|---|
| 0 | no stick turning; the stick's left/right also become bindable keys (§9.2) |
| above 0, up to 10 | smooth turn: the value times the filtered stick is added every frame the stick is off centre |
| above 10 | snap turn: one step of that many degrees when the stick passes 0.6; re-arms below 0.4 |

`cmd.pitch` is the headset pitch change (`QzDoom_OpenXR.cpp:219`; `hw_openxrdevice.cpp:722-732`).
`cmd.roll` is never written (§2.1). The PC OpenVR port has the same logic
(`gl_openvr.cpp:1820-1860`, `:1421-1455`; `qzdoom_common.cpp:119`).

A side effect to know: both adders pass through `LookAdjust`, which multiplies by the ready weapon's
`FOVScale` and `LookScale` when positive (`g_game.cpp:921-940`, `:948`, `:990`). `A_ZoomFactor` sets
`FOVScale` (`weapons.zs:510`). By source reading, a zoomed weapon scales the headset's yaw and pitch
deltas on their way into the ticcmd. Confirm on device before shipping a zooming VR weapon.

### 8.3 `cmd.upmove` is not an analogue axis on Quest

`VR_GetMove` has an `up` output fed from `remote_movementUp` (`QzDoom_OpenXR.cpp:215`), but that variable
is only declared and zeroed (`VrInputCommon.cpp:24`; `QzDoom_OpenXR.cpp:233`; no other writer in
`QuestZDoom:Projects/Android/jni/QzDoom/`), the engine discards the output (`g_game.cpp:836-839`), and the
Quest joystick manager adds no axes (`src/posix/nosdl/i_joystick.cpp:53-55`, `:87-97`). On Quest `upmove`
only ever holds the digital `+moveup`/`+movedown` values and the `land` marker (§2.1).

PC OpenVR only (HACK): the dominant stick's Y is mapped by default to the Up game axis
(`i_openVR.cpp:60-63`) and added times 2048 to `upmove` every tic (`g_game.cpp:827`, `:876`). Do not
design around it; it does not exist on the main target.

### 8.4 Digital stick flags

Stick-past-0.7 is also posted as key events (`Axis1Plus` and so on, §9.2). In the VR presets the move
stick's four directions are bound to `+moveright`, `+moveleft`, `+forward`, `+back`
(`vr/commonbinds.txt:34-37`). Because those buttons no longer move the player in VR (fact 8), their bits
`BT_MOVERIGHT`, `BT_MOVELEFT`, `BT_FORWARD`, `BT_BACK` act as "stick pushed hard" flags in `cmd.buttons`.
These keys test the **raw** stick (`VrInputDefault.cpp:486-514`), before the `vr_move_use_offhand`
rotation, and they are suppressed while the dominant grip is held.

---

## 9. VR controller mapping, traced

The Quest mapping lives in the wrapper repository: `OpenXrInput.cpp` (reads the hardware),
`VrInputDefault.cpp` (turns state into keys and movement), `VrInputCommon.cpp` (shared state),
`QzDoom_OpenXR.cpp` (glue called by the engine), `TBXR_Common.cpp` (frame loop). The engine's own
`hw_openxrdevice.cpp` contains no button code (its header says so, `hw_openxrdevice.cpp:26-29`), and
`hw_vrmodes.cpp` only defines the cvars and the stick filter (§2.10). The PC build has a second copy of
the same mapper in `src/rendering/gl/stereo3d/gl_openvr.cpp`; §9.6 lists where it differs.

In this section, unprefixed `OpenXrInput.cpp`, `VrInputDefault.cpp`, `VrInputCommon.cpp`,
`QzDoom_OpenXR.cpp`, `TBXR_Common.cpp` and `TBXR_Common.h` mean
`QuestZDoom:Projects/Android/jni/QzDoom/<file>`.

### 9.1 The pipeline (Quest)

1. **Per rendered frame**, not per tic: `OpenXRDeviceMode::SetUp` calls `TBXR_FrameSetup`
   (`hw_openxrdevice.cpp:521-525`), which reads the head pose, calls `VR_HandleControllerInput`, then
   updates haptics (`TBXR_Common.cpp:1998-2001`).
2. `TBXR_UpdateControllers` syncs the OpenXR action set and fills one state struct per hand
   (`OpenXrInput.cpp:430-501`): a `Buttons` bit mask, a `Touches` bit mask, two floats and a stick vector
   (`TBXR_Common.h:62-68`).
3. `VR_HandleControllerInput` picks which hand is dominant from `vr_control_scheme` and passes the
   face-button masks: A/B for the right hand, X/Y for the left (`QzDoom_OpenXR.cpp:401-416`).
4. `HandleInput_Default` compares old and new state and posts a key event for each change
   (`VrInputDefault.cpp:311-564`), then saves the state (`:567-568`).
5. The event goes through the bind table like any key (§7.1). The preset lumps give the result in §9.4.

**How each control is read** (`OpenXrInput.cpp`):

| Control | Read as | Lines | Threshold |
|---|---|---|---|
| Trigger | float `IndexTrigger`, then a button bit | `:469-470` (left), `:487-488` (right) | pressed above **0.5** |
| Grip | float `GripTrigger`, then a button bit | `:463-464`, `:481-482` | pressed above **0.5** |
| A, B, X, Y | boolean click | `:459`, `:461`, `:477`, `:479` | runtime's |
| Stick click | boolean | `:466`, `:484` | runtime's |
| Menu button | boolean, `xrButton_Enter` | `:458`, `:476`; bound to the left controller's menu click on the Touch profile (`:363`) and to both hands' back button on the Pico profile (`:308-309`) | runtime's |
| Stick position | 2D vector | `:494-500` | none here |
| Thumb-rest touch | boolean, in `Touches` | `:472`, `:490` | runtime's |
| A/B/X/Y touch, stick touch, trigger touch | boolean, in `Touches` | `:460`, `:462`, `:467-468`, `:471`, `:478`, `:480`, `:485-486`, `:489` | stored, **never read** |
| Controller pose | aim pose, with velocity | `:435-449` | velocity is stored (`:448`) and never read |

The two floats are written at `:463`, `:469`, `:481`, `:487` and read only by the threshold test on the
next line (search of the wrapper's `QzDoom` folder and of the engine `src/` for `IndexTrigger` and
`GripTrigger`: the struct declaration at `TBXR_Common.h:65-66` and those lines, nothing else). **The
analogue trigger and grip values stop here.** Likewise the per-button touch bits other than thumb-rest are
set and never tested (`VrInputDefault.cpp` reads `Touches` only with `xrButton_ThumbRest`, `:363-364`,
`:403-404`, `:438-439`, `:476-477`).

### 9.2 Which key each control emits (Quest)

"Grip held" means the **dominant** grip is past 0.5 and `vr_secondary_button_mappings` is on
(`VrInputDefault.cpp:52-55`). Lines are the `Joy_GenerateButtonEvents` calls in `VrInputDefault.cpp`.
Button 1 / button 2 are A / B on the right controller and X / Y on the left.

| Control | Key, no grip | Lines | Key, grip held | Lines |
|---|---|---|---|---|
| Menu button | `Escape` (either state) | `:48-49` | `Escape` | `:48-49` |
| Dominant trigger | `RTrigger` | `:338-341` | `LTrigger` | `:378-381` |
| Dominant button 1 | `Pad_A` | `:344-347` | `LThumb` | `:384-387` |
| Dominant button 2 | `Pad_B` | `:350-353` | `Backspace` | `:390-393` |
| Dominant stick click | `Enter` | `:356-359` | `Tab` | `:396-399` |
| Dominant thumb-rest touch | `Joy5` | `:362-365` | `Joy6` | `:402-405` |
| Dominant grip | `LTrigger`, **only when secondary mappings are off** | `:369-372` | (it is the shift key) | `:52-55` |
| Off-hand trigger | `Shift` | `:413-416` | `Alt` | `:451-454` |
| Off-hand button 1 | `Pad_X` | `:419-422` | `PgDn` | `:457-460` |
| Off-hand button 2 | `Pad_Y` | `:425-428` | `PgUp` | `:463-466` |
| Off-hand stick click | `Space` | `:431-434` | `Home` | `:469-472` |
| Off-hand thumb-rest touch | `Joy7` | `:437-440` | `Joy8` | `:475-478` |
| Off-hand grip | `RThumb` | `:442-445` | `DPadUp`, only when `vr_two_handed_weapons` is off | `:480-483` |
| Primary stick down / up (past 0.7) | `MWheelDown` / `MWheelUp`, and `Axis4Minus` / `Axis4Plus` | `:311-320`, `:516-524` | `Axis8Minus` / `Axis8Plus` | `:556-564` |
| Primary stick right / left | `Axis3Plus` / `Axis3Minus`; also `MWheelLeft` / `MWheelRight` only when `vr_snapTurn` is 0 | `:496-504`, `:323-331` | `Axis7Plus` / `Axis7Minus` | `:536-544` |
| Secondary stick right / left | `Axis1Plus` / `Axis1Minus` | `:486-494` | `Axis5Plus` / `Axis5Minus` | `:526-534` |
| Secondary stick down / up | `Axis2Minus` / `Axis2Plus` | `:506-514` | `Axis6Minus` / `Axis6Plus` | `:546-554` |

Notes on the table:

- "Primary" stick is the dominant hand's and "secondary" the off hand's, unless `vr_switch_sticks` swaps
  them (`VrInputDefault.cpp:57-71`).
- One stick threshold, 0.7, with no hysteresis. A stick resting near 0.7 can chatter.
- Pressing or releasing the dominant grip while another control is held **releases one key and presses
  the other**. For example trigger held, then grip pressed: `RTrigger` up and `LTrigger` down in the same
  frame, because each call tests "pressed AND grip state" (`:338-341`, `:378-381`). A hold that must
  survive the grip being squeezed needs both keys bound, or secondary mappings off.
- Keys are posted whatever the menu state. Only the movement, turn, teleport and hand-pose block is gated
  on "no menu" (`VrInputDefault.cpp:121`). This is what lets the controller drive menus (§11.1).
- The four wheel keys are skipped in cinema mode (`VrInputDefault.cpp:308`). The flag is cleared at start
  (`QzDoom_OpenXR.cpp:62`, `:247`) and has no other writer in the wrapper, but the engine's `cinemamode`
  console command toggles it on the Quest build (`hw_openxrdevice.cpp:776-790`; §8.2).
- In `InputProcess` these arrive as `InputEvent.Key_Pad_RTrigger`, `Key_Joy5`, `Key_JoyAxis5Plus` and so on
  (§2.8).

### 9.3 What each cvar changes (Quest)

| Cvar | Effect on input | Citation |
|---|---|---|
| `vr_secondary_button_mappings` on (default) | dominant grip is a shift key: the "grip held" column exists and the grip itself emits nothing | `VrInputDefault.cpp:52-55`, `:369-372` |
| ... off | no shift layer; dominant grip emits `LTrigger` (alt-fire in the presets); the "grip held" keys can never fire | same |
| `vr_switch_sticks` | swaps which hand's stick is "primary" (turn, wheel keys, `Axis3/4/7/8`) and "secondary" (move, teleport arm, `Axis1/2/5/6`). Buttons, triggers and grips do not move. | `VrInputDefault.cpp:57-71`, `:231-245`, `:268` |
| `vr_control_scheme` 0 | right hand dominant; A/B are "dominant buttons", X/Y "off-hand buttons" | `QzDoom_OpenXR.cpp:403-408` |
| `vr_control_scheme` 10 | left hand dominant; X/Y are the dominant buttons | `QzDoom_OpenXR.cpp:409-415` |
| `vr_control_scheme` 11 | left hand dominant for trigger, grip, stick click and thumb-rest, but the face buttons keep the right-handed roles (A/B emit `Pad_A`/`Pad_B`) | `VrInputDefault.cpp:83-94` |
| `vr_two_handed_weapons` on (default) | off-hand grip pressed within 0.5 m of the dominant hand sets `weaponStabilised`; releasing it clears it. The dominant weapon's aim then follows the line between the hands, and the playsim sets `WF_TWOHANDSTABILIZED` and disables the off-hand weapon. Grip + off-grip emits no key. | `VrInputDefault.cpp:123-142`, `:163-176`, `:480-483`; `p_pspr.cpp:512-515` |
| `vr_snapTurn` | §8.2; at 0 the stick's left/right also emit the wheel keys | `VrInputDefault.cpp:268-295`, `:323-331` |
| `vr_teleport` | the move stick no longer writes the ticcmd; pushing the secondary stick forward past 0.7 arms a teleport and letting it fall back fires it; the engine then moves the pawn from the **renderer** | `VrInputDefault.cpp:230-237`; `g_game.cpp:844-847`; `hw_openxrdevice.cpp:612-652` |
| `vr_move_use_offhand` | the move vector is rotated to the off-hand controller's yaw before it reaches the ticcmd (§8.1) | `VrInputDefault.cpp:197-201`, `:253-257` |
| `vr_weaponRotate` | pitch offset applied to both hand orientations (pose, not input) | `VrInputDefault.cpp:158-160`, `:193-195` |
| `vr_joy_mode`, `vr_use_alternate_mapping` | **no effect on Quest**: neither name appears in the wrapper's `QzDoom` folder | search: `grep -n "vr_joy_mode\|vr_use_alternate" QuestZDoom:Projects/Android/jni/QzDoom/*`, no hits |

**Consequence for mods.** A fixed key code is not a fixed physical button: it moves with
`vr_control_scheme`, `vr_switch_sticks` and `vr_secondary_button_mappings`. Prefer a bound command and let
the player place it.

### 9.4 What the presets bind those keys to, and what is left over

With the source defaults (`cl_defaultconfiguration` 1) and `vr_mode` already 15, `vr/commonbinds.txt` then
`vr/defbind1.txt` are applied, later lines winning (`c_bind.cpp:737-763`, `:725-727`). The tables below
describe that case. **By source a first launch is not that case:** see "First launch" at the end
of this section.

| Key | Bound to | Lump line |
|---|---|---|
| `RTrigger` | `+attack` | `vr/commonbinds.txt:22` |
| `LTrigger` | `+altattack` | `vr/commonbinds.txt:23` |
| `Shift` | `+oh_attack` (overrides `+speed`) | `vr/defbind1.txt:9`; `vr/commonbinds.txt:6` |
| `Alt` | `+oh_altatk` | `vr/defbind1.txt:8` |
| `RThumb` | `+speed` | `vr/defbind1.txt:10` |
| `Pad_A`, `Space` | `+use` | `vr/commonbinds.txt:18`, `:7` |
| `Pad_B` | `+jump` | `vr/commonbinds.txt:19` |
| `Pad_X`, `Enter` | `invuse` | `vr/commonbinds.txt:21`, `:5` |
| `Pad_Y`, `Tab` | `togglemap` | `vr/commonbinds.txt:20`, `:8` |
| `LThumb` | `crouch` | `vr/commonbinds.txt:32` |
| `Backspace` | `menu_main` | `vr/commonbinds.txt:15` |
| `PgUp` / `PgDn` | `invnext` / `invprev` | `vr/commonbinds.txt:12-13` |
| `Home` | `land` | `vr/commonbinds.txt:14` |
| `MWheelDown` / `MWheelUp` | `weapnext` / `weapprev` | `vr/commonbinds.txt:9-10` |
| `MWheelLeft` / `MWheelRight` | `invprev` / `invnext` | `vr/commonbinds.txt:3-4` |
| `Axis1Plus/Minus`, `Axis2Plus/Minus` | `+moveright`, `+moveleft`, `+forward`, `+back` | `vr/commonbinds.txt:34-37` |
| `Axis7Plus` / `Axis7Minus` | `switchhand 0` / `switchhand 1` | `vr/defbind1.txt:6-7` |
| `Axis8Plus` / `Axis8Minus` | `weapprev 1` / `weapnext 1` | `vr/defbind1.txt:4-5` |
| `DPadUp` | `togglemap` | `vr/commonbinds.txt:29` |
| `Escape` | nothing; the menu code opens the main menu on it directly (`menu.cpp:857-863`) | — |

So on a default Quest config the physical layout is: dominant trigger fires, grip + dominant trigger
alt-fires, off-hand trigger fires the off-hand weapon, grip + off-hand trigger alt-fires it, off-hand grip
runs, A uses, B jumps, X uses an item, Y toggles the map, the turn stick's up/down cycles weapons, and
grip + turn stick moves weapons between hands or cycles the off-hand weapon.

**Emitted on Quest but unbound in the VR preset lumps** (so a KEYCONF `defaultbind` will take them; none of
`vr/commonbinds.txt`, `vr/defbind0.txt`, `vr/defbind1.txt`, `vr/defbind2.txt`, `vr/defbind3.txt` names
`axis5`, `axis6` or `joy5`-`joy8`):

| Key | Gesture | Usefulness |
|---|---|---|
| `Axis5Plus` / `Axis5Minus` | grip + move stick right / left | good: free and distinct |
| `Axis6Plus` / `Axis6Minus` | grip + move stick up / down | down is good; up (`Axis6Plus`) is `+attack` in the first-launch state (see "First launch" below) |
| `Joy5`, `Joy7` | resting a thumb on the dominant / off-hand thumb rest | a touch, not a press: fires whenever the thumb rests. Only on controllers that report it. |
| `Joy6`, `Joy8` | the same with the grip held | as above |
| `Axis3Plus` / `Axis3Minus` | turn stick right / left | fires together with every stick turn; only useful with `vr_snapTurn` 0 |
| `Axis4Plus` / `Axis4Minus` | turn stick up / down | fires together with the weapon-wheel keys |

No other controller key is free under those lumps. That is the hard limit on "works out of the box" VR binds:
**four clean directions (grip + move stick), plus thumb-rest touches; in the first-launch state only three
of the directions (see "First launch" below).**

Also free: double-click binds. Every key has a second bind slot fired by two presses within 571 ms
(`c_bind.cpp:864-869`, `:876`). KEYCONF cannot set them; the player can, in the menu
(`menudef.txt:539-550`). The "Koopa" preset uses them (`vr/defbind3.txt:12`, `:21`, `:26`).

**These presets only reach a new config.** At startup the defaults are applied, then every bind section
found in the player's ini **replaces** its set wholesale (`gameconfigfile.cpp:821-835`). A player with an
existing ini has whatever they saved.

**First launch (by source the VR common lump is skipped; confirm once on device).** `C_SetDefaultKeys` picks
`engine/vr/commonbinds.txt` only if `vr_mode` is 10 or 15 at that moment, otherwise the flat-screen
`engine/commonbinds.txt` (`c_bind.cpp:739-742`). `vr_mode` is compiled with default 0 and is forced to 15
only inside its own callback (`hw_vrmodes.cpp:56-61`). Callbacks are switched off before the game setup
(`d_main.cpp:3245`), the default binds are built at `d_main.cpp:3356`, and callbacks are switched on
only at `d_main.cpp:3395` (`c_cvars.cpp:268-269`, `:611-624`). Every other route was checked and is
closed in the source that is checked out: no other code in either repository assigns `vr_mode` (the
wrapper's native files never name it and hand the engine only the parsed command line,
`QzDoom_OpenXR.cpp:296`; `d_main.cpp:3981-3985`); the Android makefile defines `USE_OPENXR` and
`__MOBILE__` (`mobile/Android_src.mk:9`, `:15`) but no block under either changes the cvar's default or
`C_SetDefaultKeys`; the shipped command line has no `+set`, `-config` or `-exec` (Not settled, item 1);
the two bundled mods set no engine cvar and bind nothing; and nothing rebuilds the binds afterwards,
since `C_SetDefaultBindings` / `C_BindDefaults` are called only from the startup key setup
(`gameconfigfile.cpp:821`) and from the player-run commands `controlpreset`, `binddefaults`,
`reset2defaults` and `resetb2defaults` (`c_bind.cpp:825-841`; `doommenu.cpp:633-651`). At exit every bind
is written to the game's ini section (`gameconfigfile.cpp:968-978`; `c_bind.cpp:425-445`), and the next
start replaces the set with that section, so a first-launch result persists. **No shipped file sets `vr_mode` early
either.** A `DEFCVARS` lump in a base file would be read at `d_main.cpp:3323`, before the key setup, and
could do it (`src/d_defcvars.cpp:46-54`, `:145-155`; `c_cvars.cpp:760-768`), but there is none: a search
of `wadsrc/`, `wadsrc_extra/`, `wadsrc_bm/`, `wadsrc_lights/` and `wadsrc_widepix/` for a `DEFCVARS` lump
finds nothing, and the only lump in them that names `vr_mode` is the options menu (`menudef.txt:3330`,
`:3338`). The launcher copies the command line, four `res/*.pk3` archives (built from those folders,
`wadsrc_extra/CMakeLists.txt:1`), the two mods, six profiles, a soundfont and two FM banks, and no ini
(`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:271-297`).

**So, by source, a first launch with no config reads the flat `engine/commonbinds.txt` plus
`vr/defbind1.txt`, and that result is saved.** Limits of this reading: the shipped `.pk3` archives are
built from these folders and were not opened, and the separate launcher app was not read. Confirm once
on device (Not settled, item 1). The Controls menu's reset-to-defaults row (`menudef.txt:565`;
`src/menu/doommenu.cpp:648-651`) re-reads the lumps with `vr_mode` at 15 and gives the VR tables above, so
both states exist among real players.

What each state does to the keys of §9.2 (main bind set; produced by reading
`wadsrc/static/engine/commonbinds.txt:3-80` and the five `vr/` lumps against the §9.2 key list):

| State | Controller keys with a bind | Controller keys left free |
|---|---|---|
| First launch: flat common + `vr/defbind1.txt` | `RTrigger` `+attack`, `LTrigger` `+altattack`, `Shift` `+oh_attack`, `Alt` `+oh_altatk`, `RThumb` `+speed`, `Pad_A` `+use`, `Pad_Y` `+jump`, `LThumb` `crouch`, `Tab` `togglemap`, `DPadUp` `togglemap`, `PgUp` `+moveup`, `PgDn` `+lookup`, `Home` `land`, the four wheel keys, `Axis3Plus` `+altattack`, `Axis6Plus` `+attack`, `Joy5` `weapprev`, `Joy6` `weapnext`, `Joy7` `pause`, `Joy8` `menu_main`, `Axis7Plus/Minus`, `Axis8Plus/Minus` (`commonbinds.txt:16-17`, `:20`, `:34`, `:40-41`, `:45-48`, `:53-56`, `:62`, `:65`, `:70-73`, `:78-79`; `vr/defbind1.txt:4-10`) | `Pad_B`, `Pad_X`, `Enter`, `Space`, `Backspace`, `Axis1Plus/Minus`, `Axis2Plus/Minus`, `Axis3Minus`, `Axis4Plus/Minus`, `Axis5Plus/Minus`, `Axis6Minus` |
| VR common + preset 1 (Dual Wield, the default) | the first table of this section | `Axis3Plus/Minus`, `Axis4Plus/Minus`, `Axis5Plus/Minus`, `Axis6Plus/Minus`, `Joy5`-`Joy8` |
| VR common + preset 0 (Pre 1.3.0) | VR common, with `Alt` `+strafe`, `PgUp`/`PgDn` `+moveup`/`+movedown` (`vr/defbind0.txt:9`, `:19-20`) | the same, plus `RThumb`, `Axis7Plus/Minus`, `Axis8Plus/Minus` |
| VR common + preset 2 (Classic, an empty lump) | VR common only | the same as preset 0, plus `Alt` |
| VR common + preset 3 (Koopa) | VR common, re-pointed, plus `Alt`, `Axis8Plus/Minus` and a line that touches `Axis7Plus` (`vr/defbind3.txt:33-40`, `:77`) | `Axis3Plus/Minus`, `Axis4Plus/Minus`, `Axis5Plus/Minus`, `Axis6Plus/Minus`, `Joy5`-`Joy8`, `RThumb`, `Axis7Minus` |

**Free in every state:** `Axis3Minus`, `Axis4Plus`, `Axis4Minus`, `Axis5Plus`, `Axis5Minus`, `Axis6Minus`. The
first three belong to the turn stick and fire with every turn or weapon-wheel push, so the usable ones
are three: **grip + move stick right, left and down** (`Axis5Plus`, `Axis5Minus`, `Axis6Minus`). Grip + move
stick up (`Axis6Plus`) fires the weapon in the first-launch state, and the thumb-rest touches
(`Joy5`-`Joy8`) cycle weapons, pause and open the menu there, so neither is safe to take or to build a
gesture on. Those three keys also exist only while `vr_secondary_button_mappings` is on (§9.3).

**Advice.** Do not assume a free key. Give every action its own Controls row with KEYCONF
`addkeysection` + `addmenukey` (§5.1) and tell the player to bind it; a `defaultbind` on `Axis5Plus`,
`Axis5Minus` or `Axis6Minus` is a bonus that works in every state above, and only for players whose ini
does not already bind that key or that command (§5.3).

### 9.5 What is not there (both builds)

- **Analogue trigger or grip:** WALL. On Quest the floats exist in the native layer and are thresholded
  at 0.5 before anything else sees them (§9.1). Missing piece: a ticcmd field or script accessor for
  `IndexTrigger` / `GripTrigger`.
- **Per-button capacitive touch** (finger on A/B/X/Y, on the stick, on the trigger): WALL. Read into
  `Touches` and never tested (§9.1). Only thumb-rest touch becomes a key.
- **Controller velocity:** the runtime's value is stored and dropped (`OpenXrInput.cpp:448`). See
  `_BASELINE_FACTS.md` §1b for the script-side consequence.
- **Which hand pressed a shared button** (`+reload`, `+userN`): not in the ticcmd. Use the per-hand bits.
- **Turn-stick position:** only via `cmd.yaw`, mixed with head yaw (§8.2), or the 0.7-threshold keys.

### 9.6 Where the PC OpenVR port differs

The PC port (`gl_openvr.cpp:1618-2270`) emits the same key for every row of §9.2 that it has
(`gl_openvr.cpp:1877-2266`, checked call by call). Differences, by source reading:

| Topic | Quest | PC OpenVR |
|---|---|---|
| Menu button | posts `Escape` (`VrInputDefault.cpp:48-49`) | that call is commented out (`gl_openvr.cpp:1862-1866`) |
| Thumb-rest keys `Joy5`-`Joy8` | live | commented out (`gl_openvr.cpp:1936-1940`, `:1987-1992`, `:2034-2039`, `:2084-2089`) |
| Face buttons | A/B and X/Y are four different bits | both hands pass the same two OpenVR button ids (`gl_openvr.cpp:2662`, `:2669`) |
| Trigger, grip | float thresholded at 0.5 | runtime button bits (`gl_openvr.cpp:1922-1923`, `:1945-1946`); the trigger axis is identified (`:2463-2465`) and never read |
| Move stick | filtered, curved, optionally rotated, through `VR_GetMove` | joystick-device path, linear, 0.25 dead zone (§8.1) |
| Move by off hand | rotates the stick vector | `ThrustAngleOffset` on the pawn (`gl_openvr.cpp:2603-2610`) |
| `vr_joy_mode` | not read | 1 = this mapping, 0 = a legacy per-side gamepad mapping (`gl_openvr.cpp:1570-1607`, `:1870-1871`, `:2483-2487`) |
| `cmd.upmove` from a stick | never | yes (§8.3) |

### 9.7 Haptics on the Quest side (for completeness; a mod cannot call these)

The native layer has two outputs, both driven only from engine C++:

- **Controller rumble.** `VRMode::Vibrate` reaches `QzDoom_Vibrate(duration, channel, intensity)`
  (`hw_openxrdevice.cpp:755-758`), which calls `TBXR_Vibrate` with the channel as a bit mask
  (`QzDoom_OpenXR.cpp:392-395`). A request is **dropped** if that hand is still vibrating
  (`OpenXrInput.cpp:515-516`). Each frame `TBXR_ProcessHaptics` re-applies the vibration with the stored
  amplitude and counts the duration down in milliseconds, or sends a stop
  (`OpenXrInput.cpp:527-568`; called at `TBXR_Common.cpp:2001`).
- **External haptic events.** `VR_HapticEvent(event, position, intensity, angle, yHeight)` lower-cases the
  event name and passes it through JNI to the Java activity, which forwards it to an external haptics
  service if one is installed (`QzDoom_OpenXR.cpp:379-390`, `:476-488`;
  `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:126-138`). On the PC build the same function
  is an empty stub (`qzdoom_common.cpp:65-67`).

Neither is exposed to ZScript. The routes a mod can provoke are in `00_CAPABILITIES.md` §1.6-§1.6a.

---

## 10. Weapon slots and weapon selection (EXISTS, cost S)

**Slots.** Ten slots (`src/playsim/a_pickups.h:8`). A player's table is built in this order: the player
class's `Player.WeaponSlot` lists (`src/scripting/thingdef_properties.cpp:1791`), then weapons that name
their own slot with `Weapon.SlotNumber` / `Weapon.SlotPriority` (`weapons.zs:39-40`, `:72-73`), then, if
still empty, the `GameInfo` `weaponslot` lists (`gi.cpp:288-302`) (`a_weapons.cpp:390-395`). For the local
player the KEYCONF slot commands are then replayed and the ini overrides read, and the differences are sent
to the other peers (`a_weapons.cpp:410-425`, `:766-791`).

```
// in the weapon                    // or in KEYCONF
Weapon.SlotNumber 3;                weaponsection RSArcade
Weapon.SlotPriority 0.5;            setslot 3 RSBlaster RSShotgun
                                    addslotdefault 4 RSLauncher
```

Script can read the table: `player.weapons.LocateWeapon`, `GetWeapon(slot, index)`, `SlotSize(slot)`
(`weapons.zs:1225-1230`; `player.zs:3133`), and `PlayerInfo.HasWeaponsInSlot` (`player.zs:3170`).

**Selection commands**, all with an optional hand argument in this fork: `slot <n> [hand]`,
`weapnext [hand]`, `weapprev [hand]` (`g_game.cpp:352-478`). Each calls a **virtual** on the pawn to pick
the weapon: `PickWeapon(slot, checkammo, hand)`, `PickNextWeapon(hand)`, `PickPrevWeapon(hand)`
(`player.zs:2423`, `:2567`, `:2623`). A custom `PlayerPawn` can override them to change what a slot key
means. The pick runs locally and the result is sent as an item use (`g_game.cpp:369-373`, `:904-909`),
which sets `PendingWeapon` on every machine (`weapons.zs:596-601`).

**From script:** `A_SelectWeapon(class<Weapon> whichweapon, int flags = 0)`
(`wadsrc/static/zscript/actors/inventory_util.zs:786`), or set `player.PendingWeapon` in play code. A
weapon's hand is its `bOffhandWeapon` flag (`weapons.zs:597`); see `00_CAPABILITIES.md` §2.1.

**Gotchas.**

- `switchhand` is not synced (§6.5).
- The default VR preset puts next/prev weapon on the stick wheel keys (§9.4). There are no slot-number
  binds in the VR presets (`vr/commonbinds.txt:1-41`), unlike the keyboard set
  (`wadsrc/static/engine/commonbinds.txt:4-13`). A VR weapon wheel is a mod's job.
- A slot holds what the ini says for players who customised it (`a_weapons.cpp:414-424`). Use
  `weaponsection` so your mod's overrides do not collide with another mod's.

---

## 11. Menus, mouse, touch, joystick

### 11.1 Menus as an input sink in VR (brief; the HUD/UI report covers drawing)

A real menu class is the only place the engine gives a mod focus, navigation and key repeat. While a menu
is active it receives events before `G_Responder` (`d_event.cpp:97-98`). Controller key codes are mapped
to menu keys by a fixed table: `Pad_A`/`Joy1`/`Joy3`/`Joy15` select, `Pad_B`/`Joy2`/`Joy14` back, `Pad_X`
clear, shoulders page, and d-pad, left stick, `Axis1`-`Axis4` and POV 1 navigate
(`menu.cpp:730-833`). Anything else goes to the menu's own `OnInputEvent`
(`menu.cpp:853`; `menu.zs:265`), which is how the key-capture row reads raw codes
(`optionmenuitems.zs:509-522`).

- Open one from a bind with `openmenu <name>` (`menu.cpp:1046`).
- A menu is ui scope; it talks to play through `SendNetworkEvent`.
- Opening a menu drops all held buttons (fact 10).
- The player can block controllers in menus with `m_blockcontrollers` (`menu.cpp:64`, `:733`).
- On Quest the controller keeps emitting the §9.2 keys while a menu is up (`VrInputDefault.cpp:121` gates
  only movement and turning), so by the fixed table above: A selects, B goes back, either stick navigates,
  X clears a bind. The menu button's `Escape` opens the main menu when none is open (`menu.cpp:857-863`).
  The triggers do nothing in a stock menu: `RTrigger` and `Shift` are not in the table.
- While a menu is open the game view is drawn on a flat screen layer, not in the world
  (`hw_openxrdevice.cpp:541-549`). Layout is the HUD/UI report's subject.

### 11.2 Mouse

Flat-screen only. Mouse movement is posted as `EV_Mouse` and is shown to `InputProcess` first; if no
handler eats it, it turns the view (`d_main.cpp:2816-2838`). Mouse buttons and the wheel are ordinary
keys (`Key_Mouse1`.., `Key_MWheelUp`..). The VR layer reuses the four wheel key codes for the stick
(§9.2), so an `InputProcess` that sees `Key_MWheelUp` cannot tell a wheel from a thumbstick. On the
Android build the platform event pump is empty (`src/posix/nosdl/i_input.cpp:50-60`) and the `use_mouse`
cvar is declared "not used, present for scripts only" (`src/posix/nosdl/i_joystick.cpp:41`).

### 11.3 Touchscreen

Nothing. There is no touch event type: the generic event types are key down, key up, mouse, GUI and
device change (`src/common/engine/d_eventbase.h:9-14`). A case-insensitive search of `src/` for
`touchscreen`, `touch_`, `EV_Touch` and `FINGER` finds only a Windows video file and an audio header.

### 11.4 Joystick / gamepad API

Gamepads work through the same two routes as everything else: buttons and axis thresholds become key
codes (`m_joy.cpp:328-364`), and axis values are folded into the ticcmd (`g_game.cpp:799-827`). Script
gets the `JoystickConfig` struct (§2.9), which the joystick options menu uses to edit sensitivity, dead
zones and axis mapping. It has no value getter, and no script function returns a device list. On the Quest
build the device list is always empty (`src/posix/nosdl/i_joystick.cpp:57-59`, `:80-85`).

---

## 12. "I want the player to press X to do Y": the supported ways, ranked

| Rank | Goal | Way | Verdict | Netplay | Notes |
|---|---|---|---|---|---|
| 1 | Fire, alt-fire, reload, zoom or a special on the **held weapon**, per hand | weapon states + `A_WeaponReady` flags (§4) | EXISTS, S | Safe: ticcmd | Binds already exist in the VR presets for fire and alt-fire of both hands (§9.4). Reload, zoom and user buttons must be bound by the player. |
| 2 | A **hold** ability not tied to a weapon | read `player.cmd.buttons & BT_USERn` in play code (§3) | EXISTS, S | Safe: ticcmd | Zero latency, true press/hold/release. Only four bits, shared with weapons. Player binds `+userN` in Controls > Weapons. |
| 3 | Any number of **named** actions with their own menu rows, press and release | KEYCONF section + `+rs_x`/`-rs_x` aliases + `netevent` + `NetworkProcess` (§5, §6.1) | BUILDABLE, S | Safe: `DEM_NETEVENT` | The general answer. Validate in `NetworkProcess`. Keep hold state in a play-side field set by the 1/0 events. |
| 4 | A **one-shot** that should cost or need an item | alias to `use RSItem`, logic in the item's `Use` (§6.2) | EXISTS, S | Safe: `DEM_INVUSE` | No arguments, no key-up. Blocked while dead or frozen, which is usually what you want. |
| 5 | A **mode or toggle** that should persist | `user` CVAR + `toggle`, read with `CVar.GetCVar(name, player)` (§6.4) | EXISTS, S | Safe: user info | Survives restarts. Not for momentary input. |
| 6 | Trigger **ACS** | alias to `pukename` (§6.3) | EXISTS, S | Safe if the script is `NET` | For map-side logic. |
| 7 | React to a **physical key** whatever it is bound to; chords; double-taps | `InputProcess`, then `SendNetworkEvent` (§7.1) | BUILDABLE, S | Safe if only the net event crosses | Fragile in VR: key codes move with three cvars (§9.3). Use `Bindings.GetKeysForCommand` instead of constants. |
| 8 | A **button plus a hand pose** | rank 2 or 3 for the button, pose from `00_CAPABILITIES.md` §1 | BUILDABLE, S | Button safe. Pose is local: see `00_CAPABILITIES.md` and the melee deep dive | The recommended replacement for most gestures (`99_OVERLOOKED.md` §3). |
| 9 | Read the **move stick** as an axis (throttle, steering) | `cmd.forwardmove`, `cmd.sidemove` (§8.1) | EXISTS, S | Safe: ticcmd | Zero when `vr_teleport` is on; rotated when `vr_move_use_offhand` is on; 2.2-power curve. See `02_VEHICLES.md` §4.3-§4.4. |
| 10 | "Is the off-hand grip closed on the weapon?" | `player.WeaponState & WF_TWOHANDSTABILIZED` | HACK, S | **Not safe**: the flag is set from a process-wide native global (`p_pspr.cpp:512-515`; `VrInputDefault.cpp:131-142`) | Needs `vr_two_handed_weapons` on, and is cleared and re-set only when a weapon psprite changes state (`p_pspr.cpp:499-515`). |
| 11 | Four more momentary buttons in VR | bind `+left`, `+right`, `+lookup`, `+lookdown`, read their bits (§2.2) | HACK, S | Safe: ticcmd | Turns the view for flat-screen players. Confirm on device. |
| 12 | Local-only UI action (toggle a HUD panel, open a menu) | `interfaceevent` / `event`, or `openmenu` (§2.6) | EXISTS, S | Local by design | Never touch play data from here. |
| — | A 5th custom ticcmd button | — | **WALL** | — | §13 |
| — | Analogue trigger, grip, touch | — | **WALL** | — | §9.5 |

**Default to rank 3.** Use rank 2 when a tic of latency or the string traffic matters (a held action that
is checked every tic), and rank 1 when the thing is a weapon.

---

## 13. Netplay and save games

- **Synced:** the whole ticcmd (§2.1), `netevent`, `use`/`invuse`/`drop`, `puke`/`pukename`/`special`,
  slot changes, `user` and `server` CVARs.
- **Local only:** `InputProcess`, `UiProcess`, `event`, `interfaceevent`, menus, plain CVARs, the bind
  tables, `PlayInVR` (§3), the VR pose fields (see `00_CAPABILITIES.md` §1.4).
- **Engine paths that bypass the ticcmd**, by source reading. A mod cannot fix these; it can only avoid
  building on them in multiplayer:
  - `switchhand` changes weapon hands on the local pawn only (`g_game.cpp:335-350`).
  - `weaponStabilised` is a process-wide flag set by the local controller code and read by the playsim for
    every player's psprites (`QzDoom_OpenXR.cpp:54`; `VrInputDefault.cpp:131-142`; `p_pspr.cpp:512-515`;
    `p_map.cpp:4771`).
  - Teleport locomotion and room-scale movement move the pawn from the renderer
    (`hw_openxrdevice.cpp:612-652`, `:665-687`; PC: `gl_openvr.cpp:2557-2598`, `:2612-2635`).
  - `vr_control_scheme` is a local cvar read in the playsim to pick the hand (`p_map.cpp:4766`).
- **Demos** record the ticcmd and the net commands (`g_game.cpp:1383-1386`), so ranks 1-6 of §12 replay.
- **Save games.** `oldbuttons` and `original_oldbuttons` are saved (`p_user.cpp:1790`, `:1814`). Hold
  state you keep yourself from 1/0 net events is saved only if it lives in a play-side field of a
  serialised object. After a load the player may no longer be holding the key and no "0" event comes:
  clear your hold flags in the handler's load path, or prefer rank 2, where the next tic's ticcmd is the
  truth.
- **Menu open** releases every engine button (fact 10) but does not send your `-rs_x` alias: `ReleaseKey`
  is called on engine buttons only (`menu.cpp:456-463`). A custom hold can stick "on" if a menu opens
  while the key is down and the key-up is eaten by the menu. Time out or re-confirm long holds.

---

## 14. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Reading `cmd.buttons` per tic | a field read | S |
| `InputProcess` handler | one VM call per key event per handler (`events.cpp:954-963`); the engine skips handlers that do not override it (`events.cpp:2227`) | S |
| `netevent` per press | a short string and three ints in the net stream (`events.cpp:386-392`), then one VM call per handler that overrides `NetworkProcess` (`events.cpp:2324-2327`) | S |
| `netevent` every tic | the same, 35 times a second per player | S-M; avoid, use a ticcmd bit |
| KEYCONF | parsed once at startup | S |
| `Bindings.GetKeysForCommand` in `InputProcess` | a scan of 452 bind strings per call (`c_bind.cpp:461-490`) | S per key event; cache it in `UiTick` if called often |

Input is not a performance area. The cost of a bad choice here is desyncs and stuck buttons, not frames.

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| More than 29 ticcmd buttons, or a mod-defined one | fixed button table (`d_main.cpp:2722-2759`) and a 29-bit net packer (`d_protocol.cpp:201-223`) | `netevent` aliases (§6.1); the four `BT_USER` bits |
| Analogue trigger / grip in script | the native layer reads both as floats and keeps only "above 0.5" (`OpenXrInput.cpp:463-464`, `:469-470`, `:481-482`, `:487-488`); no ticcmd field or accessor carries the value | two-stage feel from timing: tap vs hold on the bit |
| Finger-on-button / stick / trigger touch | read into `Touches` and never tested (`OpenXrInput.cpp:460-471`; `VrInputDefault.cpp:363-364`) | the thumb-rest touch keys `Joy5`-`Joy8` (§9.4) |
| Controller velocity from the runtime | stored and never read (`OpenXrInput.cpp:448`) | difference `AttackPos` / `OffhandPos` per tic |
| Turn-stick position separate from head yaw | summed before the ticcmd (`QzDoom_OpenXR.cpp:218`; `hw_openxrdevice.cpp:702-716`); only the `cinemamode` command separates them, by taking the head out of the view (§8.2) | bind the `Axis5`/`Axis6` grip+stick keys (§9.4) as digital directions |
| Knowing the physical button behind an event | key codes are remapped by `vr_secondary_button_mappings`, `vr_switch_sticks` and `vr_control_scheme` (§9.3) with no reverse lookup exposed | bind commands, not keys; show the key name with `KeyBindings.NameKeys` |
| Setting or clearing a player's bind from a mod | `SetBind` and `UnbindACommand` abort outside menu code (`vmnatives.cpp:1083-1097`, `:1146-1152`); KEYCONF has only `defaultbind` (`c_dispatch.cpp:178-189`) | menu rows; `defaultbind` on free keys |
| Replacing the VR presets | a mod overriding `commonbinds.txt` is fatal (`c_bind.cpp:746-752`); preset lumps are read from base files only (`c_bind.cpp:758-762`) | none; document the binds |
| Double-click and automap binds from KEYCONF | `doublebind` and `mapbind` are not whitelisted (`c_dispatch.cpp:178-189`) | the player sets them in the menu |
| `UiProcess` for VR controllers | controller events are posted as key events, never GUI events (`VrInputCommon.cpp:36`; `m_joy.cpp:340`; `events.cpp:938-951`) | `InputProcess`, or a real menu class |
| Live joystick axis values in script | `JoystickConfig` has no value getter (`menu.zs:57-94`) | `cmd.forwardmove` / `sidemove` |
| A keyboard, mouse or gamepad on Quest | the Android event pump is empty (`src/posix/nosdl/i_input.cpp:50-60`) and the activity forwards no key or motion events (§7.2) | none; design for the two controllers only |
| Calling haptics from an input handler | `QzDoom_Vibrate` and `VR_HapticEvent` are C++ only (§9.7) | `00_CAPABILITIES.md` §1.6a |
| Touchscreen | no touch event type (`d_eventbase.h:9-14`) | none |
| Net-safe "which hand is stabilising" | `weaponStabilised` is a local global (`QzDoom_OpenXR.cpp:54`; `p_pspr.cpp:512-515`) | a bound button plus a pose check |
| Per-hand `+userN` / `+zoom` | one bit each, tested for both hands (`p_pspr.cpp:102-114`) | separate weapons use different `UserN` numbers |

---

## Not settled

The Quest controller mapping is settled by the wrapper source (§9) and is not in this list. What remains
needs a headset, or a file that is in neither checkout.

1. **What a fresh Quest install's binds are.** Settled from the launcher assets: the stock
   `commandline.txt` is `qzdoom -file mods/laser-sight-0.5.5-vr.pk3 -file mods/Ultimate-Cheat-Menu.zip
   +logfile questzdoom.log` (`QuestZDoom:assets/commandline.txt:1`), and the six profile files add only
   `--supersampling 1.0 --msaa 1 -iwad <IWAD>` (`QuestZDoom:assets/profiles/commandline_Doom.txt:1` and its
   five siblings). The two `--` options are read by the native layer, not the engine
   (`QzDoom_OpenXR.cpp:554-557`). So the shipped command line sets no cvar (no `+set`, no `-config`, no
   `-savedir`), binds nothing, and loads two bundled mods, a laser sight and a cheat menu, in every
   session. The activity copies `commandline.txt` only if the file is missing, re-copies the two mod
   archives at every start, and copies no ini
   (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:271-297`); the source default is
   `cl_defaultconfiguration` 1 (`c_bind.cpp:783`).
   **The two bundled mods bind nothing (settled).** The laser sight's KEYCONF is one `AddKeySection`, three
   aliases and one `AddMenuKey`
   (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:keyconf.txt:1-7`); it has no `defaultbind`, and
   `addmenukey` only stores a title and a command for a Controls row (`keysections.cpp:143-147`), it never
   touches a bind. Its ZScript has no `InputProcess`/`UiProcess` override and no bind call (search of the
   archive's `.zs` files for `InputProcess`, `UiProcess`, `IsUiProcessor`, `SetBind`: no hits); its MENUDEF
   adds a second `Control` row for the same command
   (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:menudef.txt:29`). The cheat menu is a single MENUDEF of
   `Command` rows appended to the options menu (`QuestZDoom:assets/mods/Ultimate-Cheat-Menu.zip:Menudef.txt:15`,
   `:49-65`). So neither mod changes a default bind or takes any key of §9.4. What a stock install does
   carry before the player's mods load: one extra event handler
   (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:mapinfo.txt:3`), the mod's `user` cvars, one key
   section and the menu entries. `toggle_laser_sight`, which the Koopa preset puts on `home`
   (`vr/defbind3.txt:48`), is that mod's alias (`...laser-sight-0.5.5-vr.pk3:keyconf.txt:3`): the bind text
   is looked up in the command table, where aliases live (`c_dispatch.cpp:262-267`), so it resolves on a
   stock install, and does nothing (a developer-level "Unknown command" message, `c_dispatch.cpp:316`) if
   the player removes the mod from the command line.
   **First-launch lump: settled by source, not confirmed on device.** No `DEFCVARS` lump exists in any of
   the engine's resource folders and the launcher ships no ini, so by source a first launch with no
   config reads the flat `engine/commonbinds.txt` plus `vr/defbind1.txt` (§9.4, "First launch", with the
   key table). What the source cannot show: the shipped `.pk3` archives are built from those folders and
   were not opened, and the separate launcher app, which could write an ini, was not read. Test, once: on
   a clean install, start a game, quit, read `vr_mode` and the `[Doom.Bindings]` section of the ini, and
   check `Joy5`-`Joy8`, `Axis6Plus`, `Axis3Plus`, `Pad_B` and `Axis1Plus` against the two rows of the §9.4
   table.
2. **Which headsets report thumb-rest touch.** `Joy5`-`Joy8` fire only if the runtime reports
   `thumbrest/touch` for the active controller profile (`OpenXrInput.cpp:259-260`, `:365-366`, `:472`,
   `:490`). Test: an `InputProcess` handler that prints `e.KeyScan`, on each target headset.
3. **Smooth-turn mode on device.** The test that selects it is written `abs(joy) > 0.05f` on a float
   (`VrInputDefault.cpp:269`). Whether the float or the integer `abs` is chosen by the Android toolchain
   decides whether small stick deflections turn. Test: `vr_snapTurn 5`, push the turn stick a little.
4. **Stick chatter at the 0.7 key threshold** (§9.2). There is no hysteresis in the source. Test: hold the
   move stick near 0.7 with the grip held and count `Axis5Plus` events.
5. **`BT_LEFT`/`BT_RIGHT`/`BT_LOOKUP`/`BT_LOOKDOWN` as spare VR buttons** (§2.2). Source reading says the
   bits are set and the view is untouched in VR. Test: bind them, print `cmd.buttons`, watch for any view
   movement, with and without `+strafe`.
6. **Off-hand `+NOAUTOFIRE` and `player.attackdown`** (§4): the logic is settled from source (§4, last
   gotcha; corrected 2026-12-08, see 28_GAMEPLAY_CLASSES, Conflicts). Device check still worth doing: a
   no-autofire weapon in the off hand; hold its trigger alone, then while the main hand fires.
7. **`LookAdjust` scaling headset yaw under `A_ZoomFactor`** (§8.2). Test: a weapon that zooms; turn the
   head 90 degrees while zoomed and compare the pawn's `Angle` change.
8. **Whether a KEYCONF alias can durably change an engine cvar** (§5.2). The value is set and the cvar is
   marked unsafe; what reaches the ini was not traced beyond `c_cvars.cpp:271-274`. Test: an alias that
   sets a `vr_` cvar, quit, read the ini.
9. **Stuck custom holds across menu open and save/load** (§13). Source reading predicts they can stick.
   Test: hold a `+rs_x` key, open the menu with the other hand, release, close.
10. **`cmd.upmove` from the dominant stick on PC OpenVR** (§8.3). Not relevant to Quest. Test: print
    `cmd.upmove` while pushing the stick, not flying.
11. **Cinema mode as a turn-stick axis** (§8.2). Source reading says `cmd.yaw`/`cmd.pitch` then carry the
    primary stick alone. What the view does, and whether it is usable in a headset, was not traced. Test:
    bind `cinemamode`, toggle it in a level, print `cmd.yaw` while moving the stick and while turning the
    head.

---

## Conflicts with other reports

1. **`99_OVERLOOKED.md` §4** says "the scores button is gone — any mod binding it is binding nothing".
   Only the **ticcmd bit** is gone (`constants.zs:857`; `g_game.cpp:796` ORs in zero). The `+showscores`
   button still exists (`d_main.cpp:2755`), is still read locally to draw the scoreboard
   (`src/ct_chat.cpp:238-239`), still has a Controls row (`menudef.txt:746`) and a keyboard default
   (`wadsrc/static/engine/commonbinds.txt:38`). What a mod loses is the ability to see the press in
   `cmd.buttons`.
2. **`_BASELINE_FACTS.md` §5** cites `src/QzDoom/VrCommon.h:16-27` for the cvar list and calls them cvars
   "a mod can read or set". The `EXTERN_CVAR` lines are `VrCommon.h:15-25`. Reading is fine. **Setting is
   not open to script:** `CVar.SetInt` on a cvar without the mod flag aborts unless called from menu code
   (`vmnatives.cpp:947-958`). A mod can change them through a MENUDEF option row or a console alias
   (§5.2), not from play or ui code.
3. **`00_CAPABILITIES.md` §1.5 and `99_OVERLOOKED.md` §3** call `BT_USER1`..`BT_USER4` "four free user
   buttons" / "completely free". Two qualifications from the source: the engine consumes them whenever
   the ready weapon in either hand opts in (`p_pspr.cpp:104-107`, `:111-114`, `:761-777`), and no VR
   preset binds them (`vr/commonbinds.txt:1-41`, `vr/defbind1.txt:1-10`), so they do nothing until the
   player binds them in the menu (`menudef.txt:799-802`).
4. **`00_CAPABILITIES.md` §1.5** cites `player.zs:3048` for "`player.cmd.buttons` is readable". Line 3048
   is `PlayerInfo.buttons`, a read-only alias of the same data (`p_user.cpp:1944`). `cmd` itself is
   `player.zs:3134` and its `buttons` field is `player.zs:4`. The claim is right; the line is the alias.

5. **`_BASELINE_FACTS.md` §4 and `00_CAPABILITIES.md` §0 item 4** say `VR_HapticEvent` is an empty
   function body (`src/QzDoom/qzdoom_common.cpp:65-67`). That file is the PC build's stand-in
   (`src/CMakeLists.txt:991`; it is not in `mobile/Android_src.mk`). On Quest the same function forwards
   the event to an external haptics service through JNI (`QzDoom_OpenXR.cpp:379-390`, `:476-488`), and
   `QzDoom_Vibrate` drives the controller motors (`QzDoom_OpenXR.cpp:392-395`; `OpenXrInput.cpp:508-568`).
   Still nothing a script can call (§9.7).
6. **`00_CAPABILITIES.md` §0 item 2 and `_BASELINE_FACTS.md`** describe the Quest input layer as absent.
   It is absent from the engine repository only; it is in the wrapper repository and is traced in §9.
   Two things there bear on other reports: the runtime's controller **velocity** is fetched and dropped
   (`OpenXrInput.cpp:436-448`), which is why `_BASELINE_FACTS.md` §1b holds on Quest; and on Quest
   `vr_move_use_offhand` rotates the stick vector itself (`VrInputDefault.cpp:253-257`) while the engine's
   `ThrustAngleOffset` block is compiled out (`hw_openxrdevice.cpp:653-664`), so any report that cites
   `hw_openxrdevice.cpp:655-663` for a thrust offset on Quest is citing dead code.

No conflict was found with `02_VEHICLES.md` §3.
