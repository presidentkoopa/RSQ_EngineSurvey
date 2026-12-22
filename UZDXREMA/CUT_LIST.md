# What could go

**All sixteen reports are in this list** (finished 2026-12-21). Section 1 is about 29,000 lines that nothing I read uses or gains from. Section 2 is about 9 MB of clutter, not counting Two Suns.
If you want one thing to say, it is **"do section 1"**. The boxing kit (**E**) is the one line in it to think about: Punch-Out's plans name it.

**Nothing here has been removed, and nothing will be until the owner says yes to that line.** Say the letter.
Each cut would be its own change: build it, boot it, run the netplay tests, then the next.

## 1. Easy: nothing can be using it

| | What | Size | Why it is safe |
|---|---|---|---|
| **A** | Headset code for the old OpenGL drawing path | 958 lines | Not even built |
| **B** | Android build files (`mobile/`), and `src/posix/nosdl/`, which only they name | 7,910 lines, and 1,927 more | They ask for files that are not here |
| **C** | A start-up script for QuestZDoom | 22 lines | Starts a program that is not this one |
| **D** | Old teleport method, old "steady the gun" setting, curved backdrop | About 150 lines | Each was replaced, or can never switch on |
| **E** | The boxing kit | About 5,300 lines | Nothing calls it. Written for Punch-Out on REMA; that game's plans mention it |
| **F** | Leftover Radiance calls | About 215 lines | Nothing calls them |
| **G** | Old gun and body placement switches | About 260 lines | Off, and nothing turns them on |
| **X** | Four shortcuts for working out lights | About 90 lines | Never turned on, little to gain, and not safe with more than one core building the scene |
| **AE** | The test switch for the first version of the particle call (`r_gpuparticles_legacy`) | A few dozen lines | A test that has done its job. **Changed 2026-12-21:** the old call itself was listed here too, and that was wrong. RS_Ballistics uses it in four places. It can go once those four move to `SpawnParticles` |
| **AJ** | Three machine-made files that were committed by accident (`xlat_parser.c`, `.h`, `.out`) | 3,887 lines | The build makes them itself. It is worse than clutter: the build picks up the old copy, so a change to the real file does nothing |
| **AK** | An old copy of one script file, `player_inventory.txt`, shipped in every build | 359 lines | Nothing reads it. The real one beside it ends in `.zs` |
| **AL** | An old copy of an instrument bank, `src/utility/data/xg.h` and `xg.wopn` | 5,185 lines and 62 KB | Nothing names it. The music library has its own |
| **Y** | DoomXR's "global fade", a second distance fog | About 90 lines, and a little off every draw | Off. Doom's fog and Radiance's fog both do it. It has a menu row, so somebody could have used it |

### The sim switches (13)

| | What | Size | Why it is safe |
|---|---|---|---|
| **AF** | Memory pools for things in the game (`sim_slabs`) | 444 lines, and up to 512 MB of memory back | Timed on your PC: no gain. Marked "stay off", then turned on in a clean-up |
| **AG** | Skipping things at rest, wall boxes, portal lists that did not change | About 1,300 lines | Correct, and next to no gain on your maps. **Leave `sim_portallinks` out of this** until it is timed on Heartland |
| **AH** | The recorder that asked which monsters could think at the same time | 824 lines and about 60 hooks | It answered (58 to 69% of the time on Abandon). The answer is saved |
| **AI** | The 23 good ones, **as switches**. What they do stays, for good | 23 settings and the old way behind each. Two of them (`sim_txdice`, `sim_portalplanecheck`) went on 2026-12-21 with fix 48 | Fewer settings, and two PCs can no longer differ. Do it after one pass on the Ledge, all on against all off |

## 2. Easy: clutter in the repo, not in the engine

Measured, not reported on. None of it is built.

| | What | Size |
|---|---|---|
| **H** | `_backups/`: old copies of engine files | 5.3 MB, 64 files |
| **I** | `unused/`, `doomxr-log.txt`, `log-debug.txt` | 5 files |
| **J** | `tools/netplay/session_backup_2026-11-13/` | 428 KB, 87 files |
| **K** | `tools/sim_lane/`: old test requests and settings from the sim work | About 3 MB of its 3.3. **Keep** the tests (`jobsystem_test`, eight `test_*` folders), four scripts and two result files: report 13, §7 has the list |
| **L** | Two Suns itself (`games/twosuns`, `tools/twosuns`) | 56 MB. Move it to its own repo rather than delete |

## 3. Works, but it was made for one game

| | What | Size | If it goes |
|---|---|---|---|
| **M** | Land out to the horizon (Two Suns) | 1,740 lines | Two Suns needs its own engine copy |
| **N** | Car and bike physics (Highway 95, MotoCross) | 2,270 lines and a 4.8 MB library | Those two lose their physics |
| **O** | Selaco's own hands, two-handed guns and controller buzz. Its packed map lighting and frame-time panel can go with them (12) | 2,446 lines, and about 1,000 for the two extras | Selaco's gun pack stops loading until its repo carries them. Its rooms lose their light |
| **AD** | Selaco's own particle system | 2,553 lines | Selaco's sparks, blood and smoke puffs stop. REMA's own particles are far ahead and stay. Goes with **O** |
| **P** | Ladder climbing by hand (ZelDOOM), the car seat hook (Lucky & Wild) | About 115 lines | Small losses there |
| **Q** | Eternity support (Heartland) | 3,900 lines plus data | REMA stops opening Eternity mods. **I would keep this one** |

## 4. Your choice: it works, and somebody might miss it

| | What | Size | The question |
|---|---|---|---|
| **R** | OpenVR, the old SteamVR path | 4,503 lines | It cannot carry your hands, so no avatar and no netplay hands. But it is the only VR choice in that menu that works on a fresh install today, because the engine still starts on the wrong graphics path. Fix that first, then cut this |
| **S** | Pulling things to your hand from across the room | 1,501 lines | Switched off by RS_Avatar itself. Has to leave RS_Avatar and the Fitting Room in the same change |
| **T** | Shields that block shots | About 1,300 lines | Good code, no user in RS_Avatar. Do you want shields in the engine? |
| **U** | Self-tests for the holsters | 1,344 lines | Do not lose them. Move them out of the shipped engine |
| **V** | Moving gun parts driven by your hand | 2,422 lines | Nothing I read uses it, but your VR gun packs were not read. Search them first |
| **Z** | OpenGL ES, a third drawing path for weak hardware | 8,264 lines, all stock Doom's | REMA has no use for it: no VR, none of the effects. But it is normal UZDoom code and costs little to carry. **I would leave it** |
| **W** | The engine's floor glow, wall glow extras and sweeps | About 690 lines of engine and 600 of shader, 41 script functions, a fifth of the main drawing program, and nearly all of the extra data sent with every draw | Only if GlowInTheDark becomes the glow. See S1. Look at both in the headset first. **There is a middle way:** two moves get back nearly all of that data and keep every effect (11, §4) |
| **AA** | The tornado, a funnel of mist | About 65 lines of engine, 90 of shader. 3% of the main drawing program | Nothing I read uses it, but other mods of yours do. Search for `SetTornado` first |
| **AB** | Shapes painted on floors and walls, or standing in the air | About 160 lines of engine, 220 of shader. 8% of the main drawing program | Nothing I read uses it. Search your other mods for `AddShape` first. The hit marks (stamps) are separate and stay |
| **AC** | The heatmap that paints the floor where the fighting was | About 85 lines of engine, a 113-line shader | Nothing I read uses it, and its fade is broken. Search for `HeatmapAdd`. If you like the idea, fix it instead |

## Keep, though it looks like junk

| What | Why |
|---|---|
| The OpenGL drawing path | It is what opens when Vulkan will not start. It should be the spare, not the first choice |
| Both eyes in one pass, the extra scene helpers | Off today. They are steps 1 and 3 of the plan |
| Selaco's scope camera (11, §5) | Any VR gun with a scope wants it. Leave it out of line **O** |
| Floating panels ("billboards") | Nothing I read uses them, but other mods do, and VR menus need them |
| `LSMatrix.h`, in the OpenVR folder | The live headset code uses it |
| `rs_avatar/models/avatars/hands_only` (34 MB) | It is the source of every hand pose. Leave it out of the pk3, keep it in the repo |
| The older finger solver | It takes over when the Quake VR one cannot do a gun |
| `P_ClearVRHands` | Nothing calls it, and something should |
| The `StabilizeDistance` weapon property | Old VR mods set it, and would not load without it |
