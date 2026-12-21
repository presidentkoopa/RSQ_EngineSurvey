# Check of 01_VR_RUNTIME.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `10101`, 20 of 385 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 726 | `hw_vrmodes.cpp:40` | Live code includes `LSMatrix.h` | OK |
| 2 | 287 | `rs_avatar/zscript/grab/feel.zs:16` | RS_Avatar uses the priority pulse | OK |
| 3 | 546 | `vk_openxrdevice.cpp:6736` | Rig head pitch is read here | OK |
| 4 | 341 | `p_vrreplay.cpp:32-34` | Replay commands and what they do | OK |
| 5 | 627 | `p_user.cpp:2103` | One shared "last health" | OK |
| 6 | 332 | `hw_entrypoint.cpp:808-818` | Camera views leave your eyes alone | OK |
| 7 | 414 | `p_vrdemo.cpp:84` | Roll lock setting | OK |
| 8 | 298 | `vk_openxrdevice.cpp:7419-7491` | Where the menu hangs | OK |
| 9 | 212 | `vk_openxrdevice.cpp:6306-6358` | Hands written onto the player | OK |
| 10 | 508 | `hw_weapon.cpp:1331` | Laser setting read | OK |
| 11 | 570 | `doombase.zs:1382` | `SetVRLaserRange` | OK |
| 12 | 232 | `vk_openxrdevice.cpp:5665-5680` | Stick dead zone and curve | OK |
| 13 | 646 | `remamenus.zs:403` | OFF-HAND MOVE row | OK |
| 14 | 516 | `hw_weapon.cpp:1307` | Laser head colour | OK |
| 15 | 253 | `rs_headcrouch.cpp:26` | 32 cm duck setting | OK |
| 16 | 702 | `hw_vrmodes.cpp:1529-1611` | The shared hand writer | OK |
| 17 | 392 | `vk_renderdevice.cpp:764` | Sync mode read | OK |
| 18 | 301 | `vk_openxrdevice.cpp:5970` | Pointer needs a grip | OK |
| 19 | 720 | `vk_openxrdevice.cpp:7049-7098` | Only flat layers handed over | OK |
| 20 | 234 | `vk_openxrdevice.cpp:4375-4377` | Turn speed 210 degrees a second | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 3 | OpenVR "built into your Windows version" | Also still on the menu, as "OpenVR PC" |
| Plain words 4, section 1, W4 | Drops to flat with small print | Also **saves** `vr_mode 0`, so VR stays off next time |
| Plain words 5 | "looks to do nothing" | Does nothing; the headset keeps its own rate |
| Plain words 6, W2 | "a steady buzz" | Full strength, both hands, does not stop (30 ms every 28.6 ms) |
| Which is real | OpenVR "Yes, on OpenGL only" | Runs on OpenGL; nothing stops the choice on Vulkan |
| Which is real | OpenGL and Vulkan only | New table: OpenGL, Vulkan **and OpenGL ES** are all built and all selectable |
| Which is real | - | New: a player can still land in OpenVR, and on a fresh install it is the VR choice that works |
| Table row 17 | "Nobody found" | Says plainly that it is built and can run |
| Section 17 | One build script turns OpenVR on | All four Windows build scripts do; the GitHub build does not |
| Section 19, table 19, CUT list | `mobile/` is 831 lines; "neither stock UZDoom nor DoomXR has the folder" | 7,910 lines in 15 files; **DoomXR has the same 15** |
| Section 8 | `rs_headcrouch.cpp:51-52` | `:50-51` |
| W1 | Fixing it moves everyone to 72 | Also: what happens at 90 today, "Auto" would pick the slowest rate, the log prints the setting and not the headset |
| W2 table | Poison: No owner check | **Yes**, it checks (`p_interaction.cpp:1989`) |
| W3 | Stuck until you stand | Also: a new level or toggling the setting does not clear it |
| W5 | One menu row | The off-hand row is in the classic menu too (`menudef.txt:2054`) |
| W13 | - | **New:** picking OpenVR while on Vulkan looks like a crash |
| CUT list | No coupling warnings | New table of what each cut drags with it |
| CUT list | OpenVR listed beside dead code | Says it is the only one in the list that can run |

## What I tried to break and could not

- **Refresh rate dead (W1).** Traced where the extension list comes from. It holds graphics card names only. No other path
  sets the flag.
- **Duck gets stuck (W3).** Looked for any reset: level change, menu close, headset recentre, setting change. Only the
  console command and the script service do it, and RS_Avatar calls neither.
- **Every dead menu entry (W5).** Searched every reader of each setting.
- **DoomXR's OpenGL OpenXR not built.** No CMake line names it, on any platform.
- **OpenVR sends no hands, no height.** Read every override in `gl_openvr.h`. None of the hand or room calls is there.
- **Setup runs twice a frame, 48-entry memory (W10).** Followed both callers.
- **The laser trace always runs (W9).** No setting is tested on the way in.
- **Nothing starts a teleport burst.** One definition, one declaration, no caller, no script binding.
- **The curved backdrop is never handed over.** Read the whole layer list.

## Still open

- Whether the Vulkan plus OpenVR choice really crashes. It needs a PC with SteamVR and a headset.
