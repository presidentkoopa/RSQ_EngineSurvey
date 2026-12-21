# 01. The headset layer: how REMA talks to the headset

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 and iAmErmac's DoomXR (28e693e).
**Question answered:** which VR code is real, what happens every frame, what each setting does, and what is left over from
the engines REMA was built from.

**Checked:** the source was read end to end for this area, and every line cited here was opened. A second reader went over
it afterwards (`checks/01_check.md`). **Not checked:** nothing was compiled or run, and no headset was used. Where this
report says "by reading", a run could still prove it wrong.

Hands, fingers, two-handed grip and gun weight are in `03`. Holsters and grabbing are in `04`. The body is in `02`. How
hands travel between players is in `05` and `06`.

**Short file names used here**

| Short name | Full path |
|---|---|
| `vk_openxrdevice.cpp` | `src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp` (9,373 lines) |
| `vk_openxr_handtracking.cpp` | `src/common/rendering/vulkan/stereo3d/vk_openxr_handtracking.cpp` |
| `hw_vrmodes.cpp`, `hw_vrmodes.h` | `src/common/rendering/hwrenderer/data/` |
| `vk_renderdevice.cpp` | `src/common/rendering/vulkan/system/vk_renderdevice.cpp` |
| `hw_entrypoint.cpp` | `src/rendering/hwrenderer/hw_entrypoint.cpp` |
| `hw_weapon.cpp` | `src/rendering/hwrenderer/scene/hw_weapon.cpp` |
| `qzdoom_common.cpp` | `src/QzDoom/qzdoom_common.cpp` |

---

## In plain words

1. This is the part that shows the game in your headset and reads your head and hands.
2. One way of doing that is real and works. Two older ways are still lying around.
3. One of those is dead: it is not built into the game at all. The other is built into your Windows version and still on the
   menu, as "OpenVR PC". On it friends could not see your hands and your holsters would not work. Both could go.
4. Started plainly, the game opens flat on the monitor. The start-up files are what put it in the headset. If the headset
   is not ready it drops to the flat screen with one line of small print, **and saves "VR off" for next time**.
5. **The headset refresh rate setting does nothing.** The headset stays at whatever its own software chose.
6. **In co-op your controllers can buzz for things that happen to your friend:** his shots, and a strong buzz in both
   hands that does not stop while your health and his differ.
7. **If you play standing and then sit down, the game can decide you are ducking and stay that way.**
8. Four menu entries do nothing or undo themselves: Off-hand move, Two-handed weapons, Left-handed, SlimeVR trackers.
9. A setting for the distance between your eyes has to match your headset by hand. The headset knows it and is not asked.
10. Moving, turning, menus on your hand, the hand-mounted display and the steady picture for viewers are all connected.
11. The faster way of drawing both eyes at once is built and switched off. No record says it was ever tried in a headset.

---

## Which of these is real

| Way of showing VR | `vr_mode` | Built on Windows? | Can it run? | Evidence |
|---|---|---|---|---|
| **OpenXR on Vulkan** | 15 | Yes | **Yes. This is REMA** | `hw_vrmodes.cpp:1326-1335` |
| OpenVR (SteamVR) on OpenGL | 10 | Yes | **Yes**, on OpenGL. Nothing stops you picking it on Vulkan, and by reading that crashes (W13) | `hw_vrmodes.cpp:1315-1323`, `auto-setup-windows-vr.cmd:100` |
| OpenXR on OpenGL (DoomXR's) | - | **No** | No | `src/gl/stereo3d/gl_openxrdevice.cpp` is not in `src/CMakeLists.txt`; its header is only named at `hw_vrmodes.cpp:42` |
| Phone and Quest build files | - | No | No | `mobile/Android_src.mk:544-550` lists files that are not in this repo |
| Flat 3D (glasses, side by side, and so on) | 1-9, 11-14 | Yes | Yes | `hw_vrmodes.cpp:1289-1314` |
| Flat screen | 0 | Yes | Yes, **and it is the default** | `hw_vrmodes.cpp:636` |

**The default start is flat OpenGL.** `vr_mode` is 0 and `vid_preferbackend` is OpenGL
(`src/common/rendering/v_video.cpp:92`). The comment there says why: "the OpenVR stereo path... needs a GL context by
default" (`:89-91`). With `vr_mode 15` on OpenGL the engine picks the flat screen (`hw_vrmodes.cpp:1336-1337`). VR needs
both `+vr_mode 15` and `+vid_preferbackend 1`, as the rig does (`tools/linux_rig/boot.sh:15`).

**A Windows build holds three ways of drawing, not one:**

| Way of drawing | Built on Windows? | Can a player pick it? | VR on it |
|---|---|---|---|
| OpenGL | Yes (`src/CMakeLists.txt:1396-1408`) | Yes, and it is the default (`src/common/rendering/v_video.cpp:92`) | OpenVR only |
| Vulkan | Yes | Yes. If it fails to start, the game opens in OpenGL instead (`src/common/platform/win32/hardware.cpp:84-97`) | OpenXR. REMA's |
| OpenGL ES | Yes, on by default (`CMakeLists.txt:312`, `src/CMakeLists.txt:884-901`) | Yes (`src/common/platform/win32/win32glvideo.cpp:101-103`) | None |

All three are in the video menu (`wadsrc/static/menudef.txt:1563-1568`, `:1575`) and in the launcher window
(`src/widgets/settingspage.cpp:81-105`). So `README.md:190`, "The engine is Vulkan-only", is not what the code does.

**A player can still land in OpenVR.** The 3D mode list offers "OpenVR PC" and "OpenXR Mobile"
(`wadsrc/static/menudef.txt:2959-2960`, `:3126`). A fresh install draws with OpenGL. There "OpenXR Mobile" stays flat and
"OpenVR PC" works, if SteamVR has a headset. So the one VR choice that works from the menu on a fresh install is the wrong
one.

---

## The table

"Your call" means a player feature that nothing else in the engine or RS_Avatar depends on.

| Feature | What it does | Who uses it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1. Start-up and OpenXR add-ons | Finds the headset, opens a session | Everything VR | With `vr_mode 15` | LOCAL | At start | 17 | **CORE** |
| 2. Controllers and buttons | Reads sticks, triggers, grips; turns buttons into keys | Everything VR | Yes | LOCAL, sent by COMMAND | Small | - | **CORE** |
| 3. The frame loop | Waits for the headset, reads the pose, draws, submits | Everything VR | Yes | LOCAL | The frame | - | **CORE** |
| 4. Eye picture size and colour | Resolution, brightness, eye spacing | Everything VR | Yes | LOCAL | The biggest one | - | **CORE** |
| 5. Both eyes in one pass (multiview) | Draws both eyes with one set of commands | Nobody yet | **No** | LOCAL | Meant to save time | 3 | **KEEP** (charter step 1) |
| 6. Head and hand poses into the game | Aim, hands, head reach the player | RS_Avatar, netplay | Yes | COMMAND online, direct writes alone | Small | Two writers alone | **CORE** |
| 7. Walking, turning, room movement | Stick, snap turn, teleport, real steps | Everything VR | Yes | COMMAND | Small | - | **KEEP** |
| 8. Height, crouch, recentre | Ducking, sitting | Everything VR | Yes | COMMAND | Small | Three crouch rules | **CORE** |
| 9. Hand tracking | Bare hands instead of controllers | You | Yes, if the headset can | LOCAL, sent by COMMAND | Small | 2 | **UNKNOWN** (your call) |
| 10. Vibration | Pulses, hums, mixing | RS_Avatar, Doom events | Yes | LOCAL | Small | Two old entry points | **CORE** |
| 11. Menus and pointer in VR | The menu as a floating screen, laser to click | Every menu | Yes | LOCAL | An extra picture | - | **KEEP** |
| 12. The hand-mounted HUD | Status bar on your off hand | Ordinary Doom mods | Yes | LOCAL | An extra picture | Floating HUD | **KEEP** |
| 13. Laser sight | Beam and dot, about 50 settings | Nobody in the engine or RS_Avatar by default | No | LOCAL, but its hit test is SYNCED and always runs | Two long traces per player per tic, even when off | - | **UNKNOWN** (your call) |
| 14. Desktop window and viewer camera | What a stream sees | You | Window yes, steady camera no | LOCAL | One more full-screen pass | - | **KEEP** (window), **UNKNOWN** (steady camera, your call) |
| 15. Test rig and replay | Runs VR with no headset | Netplay tests | No | COMMAND | None when off | `02` section 18 | **KEEP** |
| 16. Script hooks | Placement, vibration, input claims | RS_Avatar | Yes | LOCAL | None | - | **CORE** |
| 17. OpenVR | Old SteamVR path. It is built and it can run | No launcher and no mod in scope. A player can pick it in the 3D mode list | No | Cannot send hands | None when off | 1-8 | **CUT?** |
| 18. DoomXR's OpenGL OpenXR | Older copy of 1-8 | Nothing. Not built | No | - | None | 1-8 | **CUT?** |
| 19. Phone build files | Quest build, from DoomXR | Nothing | No | - | None | - | **CUT?** |

---

## 1. Start-up, and what happens when something is missing

1. The engine asks the OpenXR loader what the headset software needs (`src/common/rendering/stereo3d/openxr/oxr_loader.cpp:244-261`).
2. If that fails it prints "OpenXR unavailable... Falling back to vr_mode 0" and carries on flat
   (`vk_openxrdevice.cpp:2365-2391`). There is no message box, and the 0 is saved (W4). The rig's notes call this a trap:
   it "runs FLAT... with no error" (`tools/linux_rig/README.md:30-32`).
3. Otherwise it opens a session, picks a floor-level play space, and falls back to a seated one if there is none
   (`vk_openxrdevice.cpp:2792-2804`). In the fallback the height is taken once from the game's own eye height
   (`:4072-4080`).

| OpenXR add-on | What it is for | Asked for by reading | If missing |
|---|---|---|---|
| Vulkan enable, 1 or 2 | Sharing pictures with the headset | Yes, one is required (`vk_openxrdevice.cpp:2573-2585`) | No VR |
| Hand tracking | Bare hands | Yes (`:2628-2631`) | Controllers only |
| Display refresh rate | Choosing 72, 90, 120 Hz | **Never. See W1** (`:2606`) | Setting does nothing |
| Colour space | Asking for plain colours | **Never. See W1** (`:2600`) | Headset default |
| Performance counters, time conversion | Performance log columns | **Never. See W1** (`:2616`, `:2622`) | Columns read zero |
| Curved backdrop layer | A backdrop behind menus | **Never, and never drawn** (`:2595`, `:7517`) | Nothing lost |

The program still calls itself "DoomXR" to the headset software (`vk_openxrdevice.cpp:2636-2637`).

**Losing the headset.** Taking it off raises a counter (`vk_openxrdevice.cpp:3940-3943`). In single player this opens the
menu, which pauses; online it only prints a line (`src/d_main.cpp:452-470`). The session ending closes VR down
(`vk_openxrdevice.cpp:3961-3965`).

**Inherited or new.** DoomXR's code was OpenGL only. The whole Vulkan device, 9,373 lines, is new in REMA
(`docs/teardown/data/files.tsv` marks it "new").

## 2. Controllers and buttons

- 22 actions are created: two poses, buttons, sticks, touches, trigger and grip amounts, and vibration
  (`vk_openxrdevice.cpp:2832-2855`).
- The aim pose drives guns and the laser. The grip pose drives the drawn hand. They are kept apart on purpose
  (`:4427-4640`, `:4672-4714`).

| Controller | Has its own layout? | Finger touch? | Notes |
|---|---|---|---|
| Quest and Rift Touch | Yes (`:3059`) | Yes, the only one (`:3042-3058`) | Best supported |
| Valve Index | Yes (`:3084`) | No | No menu button in the layout |
| Windows Mixed Reality | Yes (`:3108`) | No | |
| HTC Vive wands | Yes (`:3013`) | No | Trackpad is used as a stick (`:4225`) |
| Anything else | Basic trigger and menu only (`:2986`) | No | Quest Pro, Pico and newer Vive controllers depend on their own software pretending to be a Touch |

- Each button is posted to the game as a keyboard or joystick key, so any Doom mod's bindings work
  (`:1618-1636`).
- Holding the main grip gives every button a second meaning (`vr_secondary_button_mappings`, on). RS_Avatar's holsters also
  want the grip. Who gets it is decided in `03` and `04`.
- `vr_control_scheme` 10 and above is left-handed. Everything in this layer reads that, not `vr_main_left`.
- A menu can ask which key a controller button sends with `Menu.VRControllerKey`
  (`src/common/menu/menu.cpp:709-717`).

**Netplay:** what is read is LOCAL. What the game gets online is COMMAND (section 6).

## 3. One frame, step by step

| Step | What happens | Where |
|---|---|---|
| 1 | Setup number one: controllers read, head updated from the *last* frame's prediction | `vk_renderdevice.cpp:1545-1555`, `vk_openxrdevice.cpp:3893-3920` |
| 2 | Wait until the headset wants a frame | `vk_openxrdevice.cpp:6688` |
| 3 | Ask where the head will be when this frame is shown | `:6716-6724` |
| 4 | Head turn and room steps worked out | `:6761` |
| 5 | Setup number two, for the main view: controllers read again, for *this* frame's time | `hw_entrypoint.cpp:307`, `:368` |
| 6 | Each eye is drawn | `hw_entrypoint.cpp:408-562` |
| 7 | Pictures are copied to the headset, one copy per eye | `vk_openxrdevice.cpp:6941-6953` |
| 8 | Layers handed over: the world, then menu, backdrop and pointer | `:7049-7098` |

Facts worth knowing:

- **One head reading per frame.** It is taken before drawing and used for the submit as well. There is no second look at
  the head just before the picture goes out. The headset's own software covers the gap.
- **Setup runs twice per level frame.** The comments say once: "one tick per displayed frame"
  (`vk_openxrdevice.cpp:3842-3845`). See W10.
- Hands are read for the same moment the picture is shown, so a held gun does not trail the world.
- The desktop window can wait until the headset has its picture. That is the default (`vr_openxr_sync_mode 1`,
  `vk_renderdevice.cpp:763-781`).

**What is drawn each frame** is one of three modes (`vk_openxrdevice.cpp:3797-3821`):

| Mode | When | What you see |
|---|---|---|
| Game | In a level, no menu | The world in both eyes |
| Menu over the world | A menu is open in a level | The world, with the menu floating in it |
| Big screen | Title, console, paused, cutscene mode, waiting for players | A flat screen in a dark room |

## 4. The picture

| Thing | How it works | Evidence |
|---|---|---|
| Resolution | The headset's own recommended size times `vr_openxr_render_scale` (0.25 to 4) | `vk_openxrdevice.cpp:2393-2419` |
| Eye spacing | **Your setting `vr_ipd`, 64 mm, not the headset's own number** | `:2189` |
| World size | `vr_vunits_per_meter`, 34 units to the metre | `:2189`, `:1093` |
| Brightness and contrast | Four fixed corrections on the way to the headset | `hw_vrmodes.cpp:685-688` |
| Sharper middle, softer edges (foveation) | **Not present for the picture.** Only the fog and smoke steps have a version, `r_effects_foveated` | `src/rendering/hwrenderer/scene/hw_drawinfo.cpp:1510-1519` |

**Eye spacing.** The headset reports where each eye is. The engine draws with its own 64 mm and then tells the headset the
picture was drawn at the headset's eye positions (`vk_openxrdevice.cpp:7041-7042`). If your headset is set to 58 or 70 mm,
depth and the size of things are a little off until you set `vr_ipd` to match. It is in the options menu
(`wadsrc/static/menudef.txt:3130`).

## 5. Both eyes in one pass (multiview)

- `vr_openxr_multiview` is off (`hw_vrmodes.cpp:673`). It is in three option pages
  (`wadsrc/static/menudef.txt:3186`, `:4951`, `:5079`).
- When on, it is used only if the graphics card allows it and the frame shows the world
  (`vk_openxrdevice.cpp:9304-9345`).
- Post-processing for both eyes at once is on by default once multiview is on (`hw_vrmodes.cpp:679`).
- `CHARTER.md` says "Single-pass stereo is already built and switched off... It has never been tested in the headset on
  record". The code agrees: it is complete, and off. How it draws belongs to report 12.

## 6. How poses reach the game

There are two different roads, and which one is used depends on whether you play alone.

| | Playing alone | In a netgame |
|---|---|---|
| Hands and head | Written straight onto your player, every drawn frame | Packed into the tic command (`vk_openxrdevice.cpp:9038-9131`) |
| Unpacked by | Nobody. Scripts read them directly | Every machine, every tic (`src/playsim/p_user.cpp:2170-2171`) |
| Where written | `vk_openxrdevice.cpp:6222-6239`, `:6306-6358`, `:6397-6433`, and again in `hw_vrmodes.cpp:1529-1611` | - |
| Switch | `VR_InputViaCommand` says which (`qzdoom_common.cpp:145-148`) | True in every multiplayer game |

- Alone, two pieces of code write the same fields each frame. The device runs last and wins.
- `vr_input_in_command 1` makes single player use the netgame road. It is a test switch, not saved
  (`qzdoom_common.cpp:144`).
- While a menu's pointer is active, your main trigger and grip are kept out of the command, so clicking does not shoot
  (`vk_openxrdevice.cpp:9102-9113`).
- `head.z` in the command is what the game's torso and holsters stand on (`:9073`, see `02` section 9).

**For reports 05 and 06.** The device also writes grip, finger, trigger, thumb, turn and two-hand fields onto your own player
from the drawing side, and this block is **not** turned off online (`vk_openxrdevice.cpp:5144-5196`, `:5341-5342`,
`:5781-5801`). On every other machine those fields stay empty. Scripts can read them
(`wadsrc/static/zscript/actors/actor.zs:1113-1205`). Class: **RISK** if game logic ever reads them. In RS_Avatar the only
live reader found is a drawing one (`rs_avatar/zscript/gear/look.zs:418`). No live desync was found.

## 7. Moving and turning

| Way of moving | How it works | Evidence |
|---|---|---|
| Stick | Small dead zone, gentle curve, then turned into ordinary Doom movement | `vk_openxrdevice.cpp:5665-5680`, `src/g_game.cpp:1300-1317` |
| Speed | `vr_move_speed`, with walk and run multipliers | `src/g_game.cpp:485-498` |
| Turning, smooth | `vr_snapTurn` at 10 or less: up to 210 degrees a second | `vk_openxrdevice.cpp:4375-4377` |
| Turning, in steps | `vr_snapTurn` above 10: one step per stick flick. Default 45 | `:4391-4417` |
| Your real steps, alone | The player is moved each frame by how far your head moved | `:6480-6488` |
| Your real steps, online | The same distance travels in the command and every machine applies it | `:4064-4069`, `:9082-9084`, `src/playsim/p_user.cpp:2203-2210` |
| Teleport | `vr_teleport`. Alone it moves you directly. Online it sends a "warp" message every machine carries out. Turning it on turns stick walking off | `vk_openxrdevice.cpp:6435-6475`, `src/g_game.cpp:1388-1411`, `:1315`, `:1347-1350` |

- Turning stops while the main grip is held and while a script has claimed the stick
  (`vk_openxrdevice.cpp:4343`, `:4353`).
- `vr_noscriptturn` (on) stops a mod's script from swinging your view. It travels online (`src/d_netinfo.cpp:98`).
- **Off-hand movement direction does nothing** in this layer. See W5.
- An older "teleport by a burst of walking" is still called each tic but nothing ever starts it. See the CUT? list.
- No vignette or other tunnel-vision comfort option was found in this layer.

## 8. Height, ducking, sitting, recentring

**Three rules can press crouch. One runs at a time.**

| Rule | When | How | Evidence |
|---|---|---|---|
| Duck presses the crouch button | `vr_crouch_use_button` on (default) | Head 32 cm under your tallest height presses crouch | `src/playsim/rs_headcrouch.cpp:26`, `:38-57`, `src/g_game.cpp:1359` |
| Ducking sets the crouch amount directly | That setting off, alone | Written each drawn frame | `vk_openxrdevice.cpp:6243-6251` |
| Ducking presses crouch by share of height | That setting off, online | Under 82% presses, over 90% lets go | `src/g_game.cpp:158-210` |

**Sitting down can hold crouch down for good (by reading).** Rule one remembers your tallest height and lets it sink one
centimetre a second, but only while you are *not* ducked (`src/playsim/rs_headcrouch.cpp:50-51`). Stand, then sit: your head
drops more than 32 cm, crouch is pressed, and the memory stops sinking. It lets go only when you rise again or something
recentres it (`:54`, `:67-73`). The file's own note says "a player who sits down is re-measured" (`:7-8`). The only ways to
recentre are a console command and a script service (`:82-85`, `wadsrc/static/zscript/rs_headcrouch.zs:13-18`). RS_Avatar
does not call it, and no menu does. The game's torso knows you are seated and is not asked.

**Height.** `vr_height_adjust` adds to the floor height everywhere. Five separate height notes are listed in `02`.

**View height is remembered from the first player class.** The device reads the class's eye height once and keeps it until
the game closes (`vk_openxrdevice.cpp:1107-1115`). A mod whose classes have different eye heights gets the first one's.

**Recentring.** Nothing listens for the headset's own recentre button: only session changes are handled
(`vk_openxrdevice.cpp:3933-3970`). The body is recentred by holding both hands at your chest (`02`, section 9). Floating
menus re-place themselves when your head jumps (`:7307-7318`).

## 9. Hand tracking (bare hands)

- On by default if the headset offers it (`vk_openxr_handtracking.cpp:19`, `vk_openxrdevice.cpp:2628-2631`). Not in any
  menu.
- Used for a hand only while that hand's controller is not tracked (`vk_openxrdevice.cpp:4254-4265`, `:4464-4474`).
- Pinch is the trigger. A fist is the grip (`:4256-4263`). Finger curl reaches the drawn fingers, see `03`.
- There is no stick, so there is no walking with bare hands alone.

## 10. Vibration

- Each hand keeps a short list of pulses. The strongest sets the power, the longest sets the time, the most important sets
  the tone (`vk_openxrdevice.cpp:9174-9255`).
- Scripts can send a pulse, a pulse with a tone, a pulse with a priority, or a steady hum
  (`wadsrc/static/zscript/doombase.zs:1395-1425`). RS_Avatar uses the priority one
  (`rs_avatar/zscript/grab/feel.zs:16`).
- A pulse ends a hum on the same hand (`vk_openxrdevice.cpp:8963`, `:9283`). They do not blend.
- Doom events (pickups, damage, quake, low health) come through `VR_HapticEvent`. In DoomXR that function was empty. REMA
  connected it (`qzdoom_common.cpp:368-387`). Two comments still call it an empty stub (`src/scripting/vmthunks.cpp:8623-8624`).
- **Connecting it woke up old code that never checked whose event it was.** See W2.

## 11. Menus and the pointer

- The menu is drawn as one picture and hung in the world as its own layer, so it stays sharp
  (`vk_openxrdevice.cpp:1145-1208`, `:7545-7968`).
- Where it hangs is `vr_overlayscreen`: 1 still, 2 follows you lazily (default), 3 fixed to your head, 4 and 5 on a
  controller (`:1229-1242`, `:7419-7491`).
- A script can place one menu by class: on a hand, or standing in the map, and give it a pointer that needs no grip
  (`src/common/menu/menu.h:384-446`, `src/common/menu/menu.cpp:651-668`). Bindings are cleared on each map.
- For other menus the pointer needs a held grip, or `vr_mouse_in_menu` (`vk_openxrdevice.cpp:5970`). It is always the
  **right** hand, also for a left-handed player (`:5969`).
- `vr_menu_keep_world` (on) keeps the world around the menu and gives back any turning you did while it was open
  (`:4125-4153`).

## 12. The HUD

- By default the status bar is a small panel on your off hand (`vr_hud_mount`, `hw_vrmodes.cpp:1095`, drawn at
  `vk_openxrdevice.cpp:7162`). The map screen has the same (`hw_vrmodes.cpp:1148`).
- `portablehud` puts it away and brings it back. Turning both off gives a floating HUD in front of you
  (`vk_openxrdevice.cpp:2458-2526`).
- It is the ordinary Doom HUD drawn into a picture, so any mod's HUD works (`hw_vrmodes.cpp:112-322`).

## 13. The laser sight

- Off by default. A beam and a dot for each hand, with target lock, colours per weapon slot and headshot colour
  (`hw_weapon.cpp:1229-1346`). About 50 settings (`hw_vrmodes.cpp:730-961`), nearly all in the options menu.
- It hides while any menu is open (`hw_weapon.cpp:1241-1243`) and is left out of mirrors unless `vr_laser_in_mirrors` is on
  (`:1212`, `:1225`).
- It can draw a friend's laser, main hand only (`:1336-1346`).
- **The hit test always runs.** Every tic, for every player and both hands, the game traces 8,192 units forward so scripts can
  read what is aimed at (`src/playsim/p_user.cpp:104-129`, `:2187`). It runs with the laser off. Readers of the result: one
  engine script (`wadsrc/static/zscript/rs_laser.zs:115`). RS_Avatar does not read it.

## 14. The desktop window

- The window shows the right eye (`vr_desktop_view 2`) through its own extra full-screen pass, so the headset's brightness
  correction does not show on the monitor (`vk_openxrdevice.cpp:7996-8012`, `:1298-1317`).
- `vr_spectator` (off) replaces that with a steadied camera: smoothed, level horizon, narrower view, and it cuts instead of
  swinging when you snap turn (`src/playsim/p_vrdemo.cpp:81-118`, `vk_openxrdevice.cpp:8148-8275`). It re-uses the eye picture.
  It does not draw the world again.
- If a mod switches your view to a camera, your eyes stay in your head (`vr_camerapanel`, on, `hw_entrypoint.cpp:808-818`).
- Pictures from in-game cameras are redrawn every third frame in VR (`vr_camtex_every`, `hw_entrypoint.cpp:770-783`). A
  mirror made that way updates at a third of your frame rate.

## 15. Running without a headset

| Tool | What it does | Evidence |
|---|---|---|
| The Linux rig | A simulated headset, for sessions with no hardware | `tools/linux_rig/boot.sh:15` |
| `vr_replay_play`, `vr_replay_record` | Hands and head from a text file, one row per tic. Needs no headset | `src/playsim/p_vrreplay.cpp:32-34` |
| `vr_rig_hmd_yaw`, `vr_rig_pose_0` and friends | Pose the head and hands from the console | `vk_openxrdevice.cpp:359-364`, `:6736-6753` |
| `rig_eyeshot` | Save what an eye sees | `:371` |
| `vr_synclog`, `vr_telemetry` | Write the game state per tic to compare two machines | `src/playsim/p_vrsynclog.cpp:38`, `src/playsim/p_vrtelemetry.cpp:32` |

None of these runs unless named on the command line. None is saved.

## 16. What scripts can do here

See "Lumps and script functions".

## 17. OpenVR, the old SteamVR path

- 4,503 lines in three files: `src/rendering/gl/stereo3d/gl_openvr.cpp` (3,784), its header (175) and
  `src/win32/i_openVR.cpp` (544). Built when `ENABLE_OPENVR` is on. The default is off (`src/CMakeLists.txt:396`), but every
  Windows build script in the repo turns it on (`auto-setup-windows-vr.cmd:100`,
  `tools/claude_bridge/scripts/mainfix_engine_build.py:91`, `tools/claude_bridge/scripts/eternity_engine_build.py:84`,
  `tools/sim_lane/configure_sim.py:28`). The GitHub build has it commented out
  (`.github/workflows/continuous_integration.yml:26`).
- **It is not dead code.** On OpenGL, with SteamVR and a headset, it starts and draws. It draws with OpenGL calls only, and
  nothing checks for that when it is picked (W13).
- **It cannot carry what matters.** It has no grip pose, no hand command, no room sample and no steady vibration. The base
  versions of those do nothing (`hw_vrmodes.h:299`, `:375-380`, `:412`, `:426`), and the OpenVR file has none of its own. So
  online nobody sees your hands, the game never builds your torso, and holsters have nowhere to be.
- It is the stated reason the engine still starts in OpenGL (`src/common/rendering/v_video.cpp:89-91`).

## 18. DoomXR's OpenGL OpenXR

`src/gl/stereo3d/gl_openxrdevice.cpp` (854 lines) and its header (104). DoomXR built it. REMA does not: the file is not in
`src/CMakeLists.txt`. The Vulkan device replaced it.

## 19. Phone build files

`mobile/` holds 15 files, 7,910 lines: six Android makefiles (831) and `mobile/src` (7,079). DoomXR has the same 15; stock
UZDoom has none. The makefiles name source files that do not exist here, such as `QzDoom/TBXR_Common.cpp`
(`mobile/Android_src.mk:544`). No CMake file or script here names the folder. `src/win32/QZDoomVR.bat` (22 lines, also in
DoomXR) starts a program called `qzdoom.exe` in OpenVR mode.

---

## Settings

"In a menu?": "REMA menu" is the engine's own tablet menu, "options" is the classic options pages. "In DoomXR?" says
whether the setting was inherited. All are this machine's own unless marked shared.

### Mode and picture

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_mode` | 0 | yes | no | 0 flat, 15 headset, 10 old SteamVR, others flat 3D | `hw_vrmodes.cpp:1267` | menudef.cpp, options, resolutionmenu.cpp | yes |
| `vid_preferbackend` | 0 | yes | no | 0 OpenGL, 1 Vulkan. **Must be 1 for VR** | `src/common/rendering/v_video.cpp:136` | options | no |
| `vid_refreshrate` | 72 | yes | no | Headset refresh rate. **No effect in VR, see W1** | `vk_openxrdevice.cpp:6571` | options | yes |
| `vr_ipd` | 0.064 | yes | no | Distance between your eyes, metres | `vk_openxrdevice.cpp:2189` | options | yes |
| `vr_vunits_per_meter` | 34.0 | yes | no | Map units per real metre. 34 makes the world life-size | `vk_openxrdevice.cpp:2189` | options | yes |
| `vr_openxr_render_scale` | 1.0 | yes | no | Resolution, times the headset's own advice | `vk_openxrdevice.cpp:2415` | REMA menu, options | no |
| `vr_openxr_fov_adjust_deg` | 0.0 | yes | no | Widens or narrows the picture | `vk_openxrdevice.cpp:2166` | options | no |
| `vr_openxr_sync_mode` | 1 | yes | no | 1: headset first, monitor after | `vk_renderdevice.cpp:764` | options | no |
| `vr_openxr_multiview` | off | yes | no | Both eyes in one pass | `vk_openxrdevice.cpp:9339` | options | no |
| `vr_openxr_multiview_postprocess` | on | yes | no | Post-processing for both eyes at once | `src/common/rendering/vulkan/renderer/vk_postprocess.cpp:140` | options | no |
| `vr_openxr_multiview_mirror_reuse` | on | yes | no | With multiview, the window re-uses the eye picture | `vk_openxrdevice.cpp:1310` | options | no |
| `vr_openxr_present_gamma_bias` | 0.886 | yes | no | Correction to the headset picture | `src/common/rendering/vulkan/renderer/vk_postprocess.cpp:481` | options | no |
| `vr_openxr_present_contrast_bias` | 0.85 | yes | no | Same | `src/common/rendering/vulkan/renderer/vk_postprocess.cpp:482` | options | no |
| `vr_openxr_present_brightness_bias` | -0.15 | yes | no | Same | `src/common/rendering/vulkan/renderer/vk_postprocess.cpp:483` | REMA menu, options | no |
| `vr_openxr_present_saturation_bias` | 1.15 | yes | no | Same | `src/common/rendering/vulkan/renderer/vk_postprocess.cpp:484` | options | no |
| `vr_eye_colorspace` | 0 | yes | no | Which kind of picture to ask the headset for | `vk_openxrdevice.cpp:3221` | no | no |
| `vr_scene_multithread` | off | yes | no | Build the two eyes' scenes on spare cores | `src/rendering/hwrenderer/scene/hw_bsp.cpp:1536` | options | no |
| `vr_screendist` | 0.80 | yes | no | Flat 3D only. No effect in the headset | `hw_vrmodes.cpp:1417` | options | yes |
| `vr_swap_eyes` | off | yes | no | Flat 3D only. In the headset it only changes which eye the window shows | `hw_vrmodes.cpp:1380` | no | yes |

### Window and viewers

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_desktop_view` | 2 | yes | no | What the window shows: -1 nothing, 1 left, 2 right, others both | `vk_openxrdevice.cpp:1284` | REMA menu, options | yes |
| `vr_desktop_view_openxr_render` | off | yes | no | Window copies the headset's own picture | `vk_openxrdevice.cpp:1303` | options | no |
| `vr_spectator` | 0 | yes | no | Steadied camera for viewers | `vk_openxrdevice.cpp:8015` | REMA menu, options | no |
| `vr_spectator_smooth` | 0.35 | yes | no | Seconds of smoothing | `src/playsim/p_vrdemo.cpp:113` | options | no |
| `vr_spectator_fov` | 70.0 | yes | no | How wide | `vk_openxrdevice.cpp:8192` | options | no |
| `vr_spectator_rolllock` | 1.0 | yes | no | Keep the horizon level | `src/playsim/p_vrdemo.cpp:84` | options | no |
| `vr_spectator_pitchfollow` | 0.85 | yes | no | How much of looking up and down viewers see | `src/playsim/p_vrdemo.cpp:83` | options | no |
| `vr_spectator_cutangle` | 30.0 | yes | no | Cut instead of swing over this many degrees | `src/playsim/p_vrdemo.cpp:103` | options | no |
| `vr_replay_camera` | on | yes | no | Same steadying when a demo plays | `src/playsim/p_vrdemo.cpp:894` | REMA menu, options | no |
| `vr_camerapanel` | on | yes | no | A game camera never takes your eyes | `hw_entrypoint.cpp:814` | no | no |
| `vr_camtex_every` | 3 | yes | no | Redraw in-game camera pictures every so many frames | `hw_entrypoint.cpp:775` | no | no |

### Moving, turning, height

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_move_speed` | 19 | yes | no | Stick speed | `src/g_game.cpp:485` | REMA menu, options | yes |
| `vr_walk_multiplier` | 1.0 | yes | no | Walk speed | `src/g_game.cpp:492` | options | yes |
| `vr_run_multiplier` | 1.0 | yes | no | Run speed | `src/g_game.cpp:496` | options | yes |
| `vr_snapTurn` | 45.0 | yes | no | 10 or less smooth, more is degrees per step | `vk_openxrdevice.cpp:4375` | REMA menu, options | yes |
| `vr_switch_sticks` | off | yes | no | Swap the two sticks | `vk_openxrdevice.cpp:1664` | REMA menu, options | yes |
| `vr_move_use_offhand` | off | yes | no | **Does nothing in OpenXR, see W5** | `src/gameconfigfile.cpp:717` | REMA menu, options | yes |
| `vr_teleport` | off | yes | no | Point and jump. Turns stick walking off | `src/g_game.cpp:1315` | REMA menu, options | yes |
| `vr_momentum` | off | yes | no | Keep sliding after you let go. Alone only | `wadsrc/static/zscript/actors/player/player.zs:1449` | options | yes |
| `vr_momentum_threshold` | 1.0 | yes | no | When sliding counts as stopped | `wadsrc/static/zscript/actors/player/player.zs:1460` | options | yes |
| `vr_noscriptturn` | on | yes | yes | A mod's script may not swing your view | `src/playsim/d_player.h:241` | no | no |
| `vr_height_adjust` | 0.0 | yes | no | Metres added to your height | `vk_openxrdevice.cpp:1093` | REMA menu, options | yes |
| `vr_crouch_use_button` | on | yes | no | On: duck presses the crouch button. Off: height sets crouch | `src/g_game.cpp:163` | REMA menu, options | yes |
| `rs_vr_headcrouch` | 0.32 | yes | no | How far you duck before crouch is pressed, metres. 0 is off | `src/playsim/rs_headcrouch.cpp:44` | no | no |
| `vr_pause_on_unfocus` | on | yes | no | Open the menu when the headset comes off | `src/d_main.cpp:461` | no | no |

### Controllers, bare hands, vibration

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_control_scheme` | 0 | yes | no | Button layout. 10 and up is left-handed | `vk_openxrdevice.cpp:9094` | REMA menu, options, vrcontrollerbindmenu.zs | yes |
| `vr_secondary_button_mappings` | on | yes | no | Main grip gives buttons a second meaning | `vk_openxrdevice.cpp:1646` | options, vrcontrollerbindmenu.zs | yes |
| `vr_joy_mode` | 1 | yes | no | 1: stick pushes can also be bound as keys. 0: they cannot | `vk_openxrdevice.cpp:1648` | options | yes |
| `vr_two_handed_weapons` | off | yes | no | **OpenVR only, see W5**. OpenXR uses `vr_support_mode` (see `03`) | only `src/rendering/gl/stereo3d/gl_openvr.cpp:2442` | REMA menu | yes |
| `vr_weaponRotate` | -30.0 | yes | no | Tilt between the controller and the gun | `vk_openxrdevice.cpp:4636` | options | yes |
| `vr_hand_tracking` | on | yes | no | Use bare hands when no controller is held | `vk_openxr_handtracking.cpp:65` | no | no |
| `vr_hand_tracking_roll` | 0.0 | yes | no | Turn the bare hand's grip | `vk_openxrdevice.cpp:4688` | no | no |
| `vr_enable_haptics` | on | yes | no | All vibration | `vk_openxrdevice.cpp:8789` | REMA menu | yes |
| `vr_shot_haptics` | on | yes | no | Buzz on every shot | `src/playsim/p_map.cpp:6739` | no | no |
| `vr_haptic_event_scale` | 1.0 | yes | no | Strength of Doom event buzzes | `qzdoom_common.cpp:373` | no | no |
| `vr_pickup_haptic_level` | 0.2 | yes | no | Item pickup | `src/g_statusbar/sbar_mugshot.cpp:334` | options | yes |
| `vr_quake_haptic_level` | 0.8 | yes | no | Earthquakes | `src/rendering/r_utility.cpp:1281` | options | yes |
| `vr_hand_window_ms` | 250.0 | yes | no | Over what time a swing is measured (see `04`) | `hw_vrmodes.cpp:2362` | no | no |
| `vr_hand_throw_window_ms` | 40.0 | yes | no | Same for a throw | `hw_vrmodes.cpp:2445` | no | no |
| `vr_hand_lever_sign` | 1.0 | yes | no | Measured by the engine itself. Do not set | `hw_vrmodes.cpp:2283` | no | no |

Nine more, `ext_haptic_level_*`, scale each kind of event (`src/playsim/p_actionfunctions.cpp:82-90`), default 1, saved.

### Menus and pointer

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_overlayscreen` | 2 | yes | no | Where the menu hangs: 1 still, 2 lazy follow, 3 fixed to the head, 4 and 5 on a controller | `vk_openxrdevice.cpp:1241` | options | yes |
| `vr_overlayscreen_always` | off | yes | no | Play on the big screen, not in the world | `vk_openxrdevice.cpp:3803` | options | yes |
| `vr_overlayscreen_size` | 1.0 | yes | no | Size | `vk_openxrdevice.cpp:1246` | REMA menu, options | yes |
| `vr_overlayscreen_dist` | 0.0 | yes | no | Distance | `vk_openxrdevice.cpp:7323` | options | yes |
| `vr_overlayscreen_vpos` | 0.0 | yes | no | Height | `vk_openxrdevice.cpp:7342` | options | yes |
| `vr_overlayscreen_bg` | 0 | yes | no | Backdrop | `vk_openxrdevice.cpp:1571` | options | yes |
| `vr_menu_keep_world` | on | yes | no | Keep the world around a menu | `vk_openxrdevice.cpp:3809` | options | no |
| `vr_menu_pointer` | on | yes | no | Laser pointer in menus | `vk_openxrdevice.cpp:5817` | menu.zs | no |
| `vr_menu_pointer_color` | 0xffffff | yes | no | Its colour | `vk_openxrdevice.cpp:7718` | options | no |
| `vr_menu_pointer_smooth` | 0.6 | yes | no | How steady it is | `vk_openxrdevice.cpp:6056` | REMA menu | no |
| `vr_mouse_in_menu` | off | yes | no | Pointer without holding grip | `vk_openxrdevice.cpp:5818` | options | no |
| `vr_menu_scroll_repeat` | 0.15 | yes | no | Seconds between scroll steps | `vk_openxrdevice.cpp:6140` | no | no |

### HUD

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_hud_mount` | on | yes | no | HUD on the off hand | `src/d_main.cpp:1350` | options | no |
| `vr_hud_mount_pos` | 1 | yes | no | Which hand or side | `hw_vrmodes.cpp:298` | options | no |
| `vr_hud_mount_scale` | 0.15 | yes | no | Size. `_xoffset`, `_yoffset`, `_zoffset`, `_pitch`, `_yaw`, `_roll` place it | `vk_openxrdevice.cpp:7176` | options | no |
| `portablehud` | off | yes | no | Put the HUD away | `hw_vrmodes.cpp:589` | options | no |
| `vr_hud_sway` | on | yes | no | Let the HUD follow a mod's camera sway | `hw_vrmodes.cpp:311` | options | no |
| `vr_hud_sway_portable` | off | yes | no | Same for the hand HUD | `hw_vrmodes.cpp:311` | options | no |
| `vr_hud_sway_scale` | 1.0 | yes | no | How much | `hw_vrmodes.cpp:314` | options | no |
| `vr_hud_sway_max` | 3.0 | yes | no | At most | `hw_vrmodes.cpp:313` | options | no |
| `vr_hud_scale` | 0.25 | yes | no | Floating HUD size | `vk_openxrdevice.cpp:2503` | options | yes |
| `vr_hud_distance` | 1.0 | yes | no | Floating HUD distance | `vk_openxrdevice.cpp:2502` | options | yes |
| `vr_hud_stereo` | 1.4 | yes | no | Floating HUD depth | `vk_openxrdevice.cpp:2463` | options | yes |
| `vr_hud_rotate` | 10.0 | yes | no | Floating HUD tilt | `vk_openxrdevice.cpp:2495` | options | yes |
| `vr_hud_fixed_pitch` | off | yes | no | Stays level when you look up | `vk_openxrdevice.cpp:2497` | options | yes |
| `vr_hud_fixed_roll` | on | yes | no | Stays level when you tilt | `vk_openxrdevice.cpp:2490` | options | yes |
| `vr_automap_mount` | on | yes | no | Map on the off hand | `src/d_main.cpp:1350` | options | no |
| `vr_automap_mount_scale` | 0.15 | yes | no | Size. The same six placement settings follow | `vk_openxrdevice.cpp:7176` | options | no |
| `vr_automap_use_hud` | off | yes | no | Map uses the HUD's placement | `vk_openxrdevice.cpp:2455` | options | yes |
| `vr_automap_scale` | 0.4 | yes | no | Floating map size. `_distance`, `_stereo`, `_rotate`, `_fixed_pitch`, `_fixed_roll` as for the HUD | `vk_openxrdevice.cpp:2503` | options | yes |
| `vr_automap_border` | 1 | yes | no | Frame round the hand map | `vk_openxrdevice.cpp:7196` | options | no |
| `vr_automap_border_color` | 0x636363 | yes | no | Its colour | `vk_openxrdevice.cpp:7198` | options | no |

### Laser sight

| Setting | Default | Saved? | Shared in a netgame? | What it does | Read at | In a menu? | In DoomXR? |
|---|---|---|---|---|---|---|---|
| `vr_laser_sight` | off | yes | no | Dot | `hw_weapon.cpp:1331` | REMA menu, options | no |
| `vr_laser_beam` | off | yes | no | Beam | `hw_weapon.cpp:1236` | REMA menu, options | no |
| `vr_laser_show_melee` | off | yes | no | Also with fists and empty hands | `hw_weapon.cpp:1265` | options | no |
| `vr_laser_in_mirrors` | off | yes | no | Also in mirrors | `hw_weapon.cpp:1225` | no | no |
| `vr_laser_other_players_beam` | off | yes | no | Friends' beams | `hw_weapon.cpp:1236` | options | no |
| `vr_laser_other_players_pointer` | off | yes | no | Friends' dots | `hw_weapon.cpp:1236` | options | no |
| `vr_laser_lock` | on | yes | no | React on a target | `hw_weapon.cpp:896` | REMA menu, options | no |
| `vr_laser_lock_tighten` | 0.40 | yes | no | How much the dot shrinks. `_rate` is the pulse | `hw_weapon.cpp:1114` | options | no |
| `vr_laser_headshot_react` | on | yes | no | Turn colour on a head, if a mod says it is one | `hw_weapon.cpp:1307` | REMA menu, options | no |
| `vr_laser_headshot_color` | 0xff2020 | yes | no | That colour. `_pulse` and `_pulse_speed` go with it | `hw_weapon.cpp:1320` | options | no |
| `vr_laser_color_mode` | 0 | yes | no | 0 one colour, 1 per hand, 2 per hand and dot | `hw_weapon.cpp:652` | REMA menu, options | no |
| `vr_laser_color` | 0xff0000 | yes | no | Main colour. `_offhand`, `vr_laser_dot_color`, `vr_laser_dot_color_offhand` go with it | `hw_weapon.cpp:657` | options | no |
| `vr_laser_color_per_slot` | off | yes | no | Colour by weapon slot. Ten colours, `vr_laser_color_slot0` to `slot9` | `hw_weapon.cpp:631` | options | no |
| `vr_laser_color_cycle` | off | yes | no | Rainbow. `_speed` and `_dot` go with it | `hw_weapon.cpp:1293` | options | no |
| `vr_laser_beam_alpha` | 0.3 | yes | no | See-through. `_width`, `_glow`, `_emissive`, `_taper`, `_fade` shape the beam | `hw_weapon.cpp:920` | options | no |
| `vr_laser_pointer_scale` | 0.1 | yes | no | Dot size. `_alpha`, `_glow`, `_glow_scale`, `_glow_intensity` shape it | `hw_weapon.cpp:1110` | options | no |
| `vr_laser_dot_range` | 320.0 | yes | no | How far the dot shows with nothing hit | `hw_weapon.cpp:849` | options | no |
| `vr_laser_source_offset_x` | 0.0 | yes | no | Where the beam starts. `_y`, `_z` go with it | `hw_weapon.cpp:755` | options | no |

### Debug and test only

None is saved. None is in a menu unless marked.

| Setting | Default | What it does | Read at |
|---|---|---|---|
| `vr_input_in_command` | off | Single player uses the netgame road | `qzdoom_common.cpp:147` |
| `vr_replay_play` | "" | Play hands from a file | `src/playsim/p_vrreplay.cpp:231` |
| `vr_replay_record` | "" | Record them | `src/playsim/p_vrreplay.cpp:279` |
| `vr_replay_loop` | off | Loop | `src/playsim/p_vrreplay.cpp:172` |
| `vr_synclog` | "" | Write game state per tic | `src/playsim/p_vrsynclog.cpp:190` |
| `vr_synclog_actors` | off | With every actor | `src/playsim/p_vrsynclog.cpp:219` |
| `vr_synclog_diag` | off | With extra lines | `src/playsim/p_vrsynclog.cpp:228` |
| `vr_telemetry` | "" | Write hands per tic | `src/playsim/p_vrtelemetry.cpp:130` |
| `vr_demo_debug` | off | VR demo lines | `src/playsim/p_vrdemo.cpp:729` |
| `vr_rig_pose_0` | "" | Hold the left hand at a pose | `vk_openxrdevice.cpp:459` |
| `vr_rig_pose_1` | "" | Hold the right hand | `vk_openxrdevice.cpp:459` |
| `vr_rig_pose_yaw` | 0.0 | Turn both | `vk_openxrdevice.cpp:470` |
| `vr_rig_hmd_yaw` | 0.0 | Turn the head | `vk_openxrdevice.cpp:6736` |
| `vr_rig_hmd_pitch` | 0.0 | Nod the head | `vk_openxrdevice.cpp:6736` |
| `vr_posestats` | off | Tracking figures | `vk_openxrdevice.cpp:4735` |
| `vr_grip_debug` | off | Who has the grip | `vk_openxrdevice.cpp:5056` |
| `vr_haptic_debug` | off | Every pulse | `vk_openxrdevice.cpp:8791` |
| `vr_body_debug` | off | Floor and height lines | `vk_openxrdevice.cpp:8490` |
| `vr_height_diag` | off | Height lines | `vk_openxrdevice.cpp:8549` |
| `vr_handcmd_debug` | 0 | What the command carries | `vk_openxrdevice.cpp:9123` |
| `vr_openxr_debug_submit_mode` | 0 | What is handed to the headset. In the developer menu | `vk_openxrdevice.cpp:6922` |
| `vr_devlog` | off | Rig lines in the log | `src/r_data/models.cpp:1606` |

---

## Lumps and script functions

This layer has no lumps of its own.

| Script function | What it does | Where declared | Class |
|---|---|---|---|
| `Level.VRHaptic(hand, strength, ms)` | One pulse | `wadsrc/static/zscript/doombase.zs:1395` | LOCAL |
| `Level.VRHapticFreq(hand, strength, ms, hz)` | One pulse with a tone | `:1400` | LOCAL |
| `Level.VRHapticEx(hand, strength, ms, hz, priority)` | One pulse with a priority. RS_Avatar uses it | `:1416` | LOCAL |
| `Level.VRHapticHold(hand, strength, hz)` | A hum until set to 0. Any pulse on that hand ends it | `:1425` | LOCAL |
| `Level.SuppressVRInput(on, claim)` | Take the sticks. RS_Avatar uses it | `:1322` | LOCAL |
| `Level.ForceVRLaser(on, hand)` | Turn the laser on from script | `:1366` | LOCAL |
| `Level.SetVRLaserRange(range, hand)` | Limit its length | `:1382` | LOCAL |
| `Level.SetVRHudDepth(metres)` | Move a drawn screen nearer or further | `:1390` | LOCAL, screen code only |
| `Menu.SetVRPlacement(class, where, flags, width, offset)` | Hang one menu on a hand or in the map | `wadsrc/static/zscript/engine/ui/menu/menu.zs:252` | LOCAL |
| `Menu.SetVRWorldAnchor(class, pos, yaw, width)` | Stand it at a map point | `:256` | LOCAL |
| `Menu.VRControllerKey(hand, button, gripLayer)` | Which key a button sends | `:281` | LOCAL |
| `Menu.VRControllerBuiltIn(hand, button, gripLayer)` | What a button does that no key controls | `:293` | LOCAL |
| `player.GetVRHand(hand)`, `.GetVRHead()`, `.GetVRHandInput(hand)` | A player's hands, head and buttons, any player | `wadsrc/static/zscript/actors/player/player.zs:3875`, `:3955`, `:3943` | COMMAND. Safe in game logic. See `05` |

The rule for game logic: read hands with `GetVRHand`, never from the pawn's grip and trigger fields (section 6).

```
// A buzz only the player who did it feels. Haptics always play on THIS machine, so check first.
if (self.player == players[consoleplayer]) Level.VRHaptic(0, 0.5, 60);
```

```
// Hang a mod's own menu on the off hand, 30 cm wide, with a pointer that needs no grip. Bind again on every map.
override void WorldLoaded(WorldEvent e)
{
	Menu.SetVRPlacement("MyTabletMenu", VRMP_FOLLOW_OFFHAND, VRMF_POINTER, 0.3);
}
```

---

## What looks wrong

Most serious first. Nothing was fixed.

### W1. Headset refresh rate, colour and performance add-ons are never switched on

At start-up the engine makes a list called `requiredInstanceExtensions`. It is the list of **graphics card** add-ons the
headset software wants (`src/common/rendering/stereo3d/openxr/oxr_loader.cpp:217-225`). The device then searches that list for
**headset** add-ons (`vk_openxrdevice.cpp:2586-2594`). A headset add-on's name can never be in it. The right test,
`HasOpenXRExtension`, is used only when the first list is missing, and VR does not start then
(`:2384-2390`, `:2588-2591`).

So these are always "not offered": refresh rate, colour space, time conversion, performance counters, curved backdrop
(`:2595-2626`). Hand tracking was added later and uses the right test (`:2628`), so it works.

*What you see:* the "refresh rate" menu entry (`wadsrc/static/menudef.txt:1410`, `:4898`) does nothing in the headset, and
the headset columns of the performance log stay at zero.
*Settles it:* the start-up line that says whether the performance counters are "available" or "not offered"
(`vk_openxrdevice.cpp:630`).
*Set your headset to 90 today:* it stays at 90. The engine leaves before it asks for anything
(`vk_openxrdevice.cpp:6555-6559`). The log still prints `requested_refresh=72`, which is the setting and not the headset
(`src/common/rendering/hwrenderer/data/hw_clock.cpp:325`, `vk_openxrdevice.cpp:1341`).
**Care when fixing:** the setting's default is 72 (`src/common/rendering/v_video.cpp:211`) and the code picks the nearest
rate (`vk_openxrdevice.cpp:6571-6582`). Fixed as it stands, everybody at 90 would be moved to 72. And the menu's "Auto" is 0
(`wadsrc/static/menudef.txt:1667-1669`), so it would pick the **slowest** rate the headset has.

### W2. In co-op your controllers buzz for your friends

| Event | Code | Checks whose event it is? |
|---|---|---|
| Healing, and the low-health heartbeat | `src/playsim/p_user.cpp:2103-2116`, `:2251` | No |
| Every shot, three places | `src/playsim/p_map.cpp:6791-6804`, `:7979-7993`, `src/playsim/p_mobj.cpp:9155-9173` | No. The line for gun weight beside each one does (`src/playsim/p_map.cpp:6796`) |
| Poison | `src/playsim/p_interaction.cpp:1998` | Yes (`:1989`) |
| Taking damage | `src/playsim/p_interaction.cpp:1477` | Yes |

The healing one is worse than it looks. This code runs for every player (`src/p_tick.cpp:1091`) and compares each player's
health with **one shared memory** of "health last time" (`src/playsim/p_user.cpp:2103`). With two players on different health,
the healthier one looks freshly healed on every tic. Each buzz lasts 30 ms (`src/QzDoom/qzdoom_common.cpp:353`) at full
strength (`src/playsim/p_actionfunctions.cpp:88`), and a tic is 28.6 ms, so one runs into the next.
*What you see:* a full-strength buzz in both hands that never stops while two players' health differs, and a kick at each
of his shots. The
low-health heartbeat in turn only plays when the shared memory happens to match, so in co-op it mostly goes missing.
The code is old; it was harmless while the function under it was empty (section 10).
*Settles it:* two players on different health with `vr_haptic_debug 1`.

### W3. Standing up and then sitting down can leave you crouched

Section 8. *What you see:* slow walking and a low view until you stand again. Nothing else in the game clears it: not a new
level, and not turning CROUCH WITH A BUTTON off and on, which leaves the remembered height alone
(`src/playsim/rs_headcrouch.cpp:45-49`).

### W4. VR falls back to the flat screen without a message you would notice, and saves it

Section 1. One console line. *What you see:* the game on the monitor and nothing in the headset.

The function is called "for current run", but it writes 0 into `vr_mode` (`vk_openxrdevice.cpp:2365-2372`), and `vr_mode` is
a **saved** setting (`hw_vrmodes.cpp:636`). So one start with the headset not ready turns VR off in the saved settings, by
reading. A launcher that passes `+vr_mode 15` puts it back every time and hides this. Anyone who set VR up from the menu
has to do it again.

### W5. Menu entries that do nothing or undo themselves

| Entry in the REMA menu | Setting | What really happens |
|---|---|---|
| OFF-HAND MOVE (`wadsrc/static/zscript/ui/menu/remamenus.zs:403`; also in the classic menu, `wadsrc/static/menudef.txt:2054`) | `vr_move_use_offhand` | Only the OpenVR path reads it (`src/rendering/gl/stereo3d/gl_openvr.cpp:2491`) |
| TWO-HANDED WEAPONS (`wadsrc/static/zscript/ui/menu/remamenus.zs:414`) | `vr_two_handed_weapons` | Same (`src/rendering/gl/stereo3d/gl_openvr.cpp:2442`). SUPPORT HAND is the real one |
| LEFT-HANDED (`wadsrc/static/zscript/ui/menu/remamenus.zs:406`) | `vr_main_left` | Set back from the control scheme each tic (`src/r_data/vr_rig.cpp:460-469`) |
| SLIMEVR TRACKERS (`wadsrc/static/zscript/ui/menu/remamenus.zs:429`) | `vr_slime_enable` | One of three switches. See `02` section 13 |
| SHOW YOUR BODY (`:411`) | `vr_body` | Waits for a switch that is in no menu. See `02` |

### W6. Eye spacing is a setting, not a measurement

Section 4. *What you see:* slightly wrong depth and scale if your headset is not at 64 mm.

### W7. The engine starts on the wrong graphics path for what it is

Defaults are flat and OpenGL (`src/common/rendering/v_video.cpp:92`, `hw_vrmodes.cpp:636`), for the sake of a path that
cannot carry hands or a body (section 17). `README.md:190` says Vulkan-only.

### W8. The menu pointer ignores left-handed players

It is always the right hand for ordinary menus (`vk_openxrdevice.cpp:5969`).

### W9. The laser's hit test runs when the laser is off

Section 13. Two traces of 8,192 units per player per tic. No cost was measured.

### W10. Setup runs twice and the notes say once

- `hw_vrmodes.h` promises "ONE NUMBER PER DISPLAYED FRAME" (`hw_vrmodes.h:316-319`). It goes up twice in a level frame
  (`vk_openxrdevice.cpp:3846`, called from `vk_renderdevice.cpp:1554` and `hw_entrypoint.cpp:368`).
- The memory of recent hand positions, used for swings and throws, holds 48 entries (`hw_vrmodes.cpp:2032`) and gets two a
  frame (`vk_openxrdevice.cpp:4626`, reached from both setups). At 120 Hz that is 0.2 seconds, less than the
  0.25 seconds a swing asks for (`hw_vrmodes.cpp:2037`). By reading; nothing was run.

### W11. The headset's own recentre is not heard

Section 8.

### W12. One memory for eye height across player classes

Section 8 (`vk_openxrdevice.cpp:1107-1115`).

### W13. "OpenVR PC" picked while drawing with Vulkan looks like a crash

The choice has no check for the way of drawing (`hw_vrmodes.cpp:1316-1323`); the OpenXR one beside it does (`:1330`). On
Vulkan with SteamVR and a headset ready, the frame loop calls the OpenVR set-up (`vk_renderdevice.cpp:1552-1554`), which
uses `GLRenderer` (`src/rendering/gl/stereo3d/gl_openvr.cpp:3117`). Only the OpenGL window ever creates that
(`src/common/rendering/gl/gl_framebuffer.cpp:170`). Without SteamVR it just stays flat (`gl_openvr.cpp:1628-1632`). By
reading. Cutting OpenVR removes it.

**For reports 05 and 06**

| Suspicion | Where |
|---|---|
| Grip, finger, trigger, thumb, turn and two-hand fields are written onto the local player from the drawing side in netgames too | Section 6 |
| `HardpointButtons` is one of them and is also **saved with the actor** (`src/playsim/p_mobj.cpp:481`), so a saved state can differ between machines | `vk_openxrdevice.cpp:5785-5801` |
| Online teleport carries whole map units and is accepted from any player with no check that teleport is allowed | `src/d_net.cpp:4277-4296` |

---

## Doubles and leftovers

### Systems that overlap

| Job | Pieces | Which wins | How known |
|---|---|---|---|
| Showing VR | OpenXR on Vulkan, OpenVR on OpenGL, OpenXR on OpenGL | The first, with `vr_mode 15` and Vulkan. The third is not built | `hw_vrmodes.cpp:1315-1338`, `src/CMakeLists.txt` |
| Writing hands onto the player, alone | The shared mode code and the device | The device. It runs after | `hw_vrmodes.cpp:1529-1611`, then `vk_openxrdevice.cpp:6306-6433` |
| Crouching from your height | Three rules | Duck-presses-button, by default | Section 8 |
| Teleport online | An older "burst" and the warp message | The message. Nothing starts a burst | `src/QzDoom/qzdoom_common.cpp:84` has no caller |
| Shot vibration | A direct buzz and an event buzz, at the same moment | Both play; the stronger sets the power | `src/playsim/p_map.cpp:6798-6799` |
| Left-handed | `vr_control_scheme` and `vr_main_left` | The first | `src/r_data/vr_rig.cpp:460-469` |
| Two hands on a gun | `vr_two_handed_weapons`, `vr_stabilize_*`, `vr_support_mode` | The last | W5 and the list below |
| Steadied picture | `vr_spectator` live, `vr_replay_camera` for demos | Not a double. Same maths, two uses | `src/playsim/p_vrdemo.cpp:81-118`, `:894` |

### CUT? candidates

| What | Lines | Evidence 1 | Evidence 2 |
|---|---|---|---|
| DoomXR's OpenGL OpenXR: `src/gl/stereo3d/gl_openxrdevice.cpp` and `.h` | 958 | Not in `src/CMakeLists.txt`, so not built | Replaced by the Vulkan device. One leftover `#include` to remove (`hw_vrmodes.cpp:42`) |
| Phone build files, all of `mobile/` | 7,910 in 15 files | The makefiles list sources that are not in the repo (`mobile/Android_src.mk:544-550`) | No CMake file or script here names the folder. It came with DoomXR |
| `src/win32/QZDoomVR.bat` | 22 | Starts `qzdoom.exe`, which is not this program's name | No script or build file here mentions it |
| **OpenVR:** `gl_openvr.cpp`, `gl_openvr.h`, `src/win32/i_openVR.cpp` | 4,503 | Needs `vr_mode 10`. The only thing here that picks it is one line in the 3D mode list (`wadsrc/static/menudef.txt:2959`), and that works only on OpenGL; no launcher does | Cannot send hands, grips or height, so neither netplay hands nor RS_Avatar can work on it (section 17) |
| Old teleport burst | About 65 (`src/QzDoom/qzdoom_common.cpp:84-94`, `:219-250`, `src/g_game.cpp:142-154`, `:1333-1345`) | Nothing calls `VR_QueueTeleportCommandBurst` | The warp message replaced it (`src/g_game.cpp:1388-1411`) |
| Old "stabilise" distance: two settings, a pawn field and a script that copies a value every tic | About 60 (`vk_openxrdevice.cpp:4870-4891`, `wadsrc/static/zscript/vr_stabilizesync.zs`, 29 lines) | The device works the value out and throws it away (`:4889-4891`) | `vr_support_mode` replaced it. **Keep the `StabilizeDistance` weapon property**, so mods that set it still load |
| Curved backdrop layer | About 25 (`vk_openxrdevice.cpp:2595-2599`, `:7517-7531`) | Never submitted: only flat layers are handed over (`:7049-7098`) | Can never be switched on (W1) |

**OpenVR is the odd one in this list.** The others cannot run. This one can. It is here because no launcher and no mod in
scope picks it and because it cannot carry hands, not because it is dead. Cutting it takes a menu choice away from players.

**What each cut drags with it**

| Cut | Also change, in the same step |
|---|---|
| OpenVR | `hw_vrmodes.cpp:41`, `:328`, `:1231`, `:1315-1323`; `src/common/menu/menudef.cpp:244-250`, `:301-303`; the menu row `wadsrc/static/menudef.txt:2959`; `src/CMakeLists.txt:396-465`, `:1088`, `:1478`, `:1584`, `:1878`; the four build scripts in section 17 |
| Old "stabilise" distance | **Two lines in the engine's own pack:** `wadsrc/static/mapinfo/common.txt:8` starts the script and `wadsrc/static/zscript.txt:56` loads it. Miss either and the game does not start. Then the pawn field: `src/playsim/actor.h:3451`, `src/scripting/vmthunks_actors.cpp:2984`, `wadsrc/static/zscript/actors/actor.zs:1076` |
| Old teleport burst | The calls that clear it: `src/QzDoom/qzdoom_common.cpp:110`, `:117`, `:268`, `src/g_game.cpp:1339`, `:1344`, `:1353`, and `src/QzDoom/VrCommon.h:62-63` |

If OpenVR goes, `vid_preferbackend` can start at Vulkan, and `vr_move_use_offhand` and `vr_two_handed_weapons` lose their
last reader. Whether the OpenGL renderer itself should stay is a question for report 12.

**`LSMatrix.h`** sits in the OpenVR folder (`src/rendering/gl/stereo3d/LSMatrix.h`, 162 lines) and must stay. The live
code uses it (`vk_openxrdevice.cpp:48`, `hw_vrmodes.cpp:40`).

---

## Not settled

| Question | What would settle it |
|---|---|
| Does the refresh rate setting really do nothing (W1)? | Settled by reading. One start with a headset and the log line at `vk_openxrdevice.cpp:630` would prove it |
| Does the co-op buzz happen as read (W2)? | Two players on different health with `vr_haptic_debug 1` |
| Do you want the laser sight, the steadied viewer camera and bare hands? | Your word. Nothing in the engine or RS_Avatar depends on them |
| Does multiview work in a headset? | A headset session. `CHARTER.md` says none is on record |
| Does anyone still start the game in OpenVR? | Your word. No launcher in this repo does. The 3D mode list still offers it |
| What the second setup call and the always-on laser trace cost | The performance log. No figure is quoted here because none was measured |
