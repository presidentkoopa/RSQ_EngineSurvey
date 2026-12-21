# 14. Content: models, textures, sound and maps

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** what can a mod ship now that stock cannot load, does each kind really work, and is anything here a danger online?

**Checked:** the source of the 87 files that load models, textures, sounds and maps, against stock. **Run:** the engine on a rig with no headset, on your `doom2.wad`, with a small
test mod holding one glTF model, one MD3 model, one DDS and one VTF picture. **Not checked:** no FBX, Source or Quake model was loaded for this report (RS_Avatar ships Source and
IQM bodies, and report `02` covers those). Sound was read, not heard: the rig has none.

**Short names:** `models_*.cpp`, `model*.h` and `fbx_*` are in `src/common/models/`. `models.cpp` is `src/r_data/models.cpp`. `ddstexture.cpp` and `vtftexture.cpp` are in
`src/common/textures/formats/`. `texturemanager.cpp` is in `src/common/textures/`. `s_sound.cpp`, `s_soundinternal.h` and `oalsound.cpp` are in `src/common/audio/sound/`. `s_doomsound.cpp`,
`s_advsound.cpp` and `rs_vrsound.cpp` are in `src/sound/`. `maploader.cpp` and `udmf.cpp` are in `src/maploader/`. `vk_renderdevice.cpp` is in `src/common/rendering/vulkan/system/`.
`filesystem.cpp` is in `src/common/filesystem/source/`. `vmthunks.cpp` is in `src/scripting/`. `doombase.zs` and `actor.zs` are the engine's own scripts.

---

## In plain words

1. REMA opens far more than stock Doom: Garry's Mod bodies, FBX, Quake 1 models, the glTF files Blender writes, Source pictures.
2. **glTF models crash the game.** The moment one is about to be drawn, REMA stops with an error. Every time, on normal settings. Seen here. The fix is small.
3. With that fault stepped around, glTF works, and so do the DDS and VTF pictures.
4. Garry's Mod bodies are safe from the same crash **by luck.** Tidying one line would bring it to them too.
5. **One online danger.** A mod can ask "how big is this model?" The answer is "don't know" until your own PC has drawn it. Two players get two answers. Seen here.
6. A second question, "where is this model right now?", is answered from your own picture and your own hands. Fine for looks, never for game rules.
7. Sound is much better than stock in VR: you hear from your head, and your gun sounds from your hand.
8. Sounds nobody can hear no longer play. That took a lag spike away on big maps.
9. Nothing here changes how a normal Doom map loads.
10. The code tells the reader to look in 83 documents. **80 of them are not in the repo.**
11. Three files (3,900 lines) are a machine-made copy that got committed by accident. They can go.

---

## The table

| Feature | What it does | Who uses it | On by default | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1.1 Source models | Garry's Mod and Half-Life 2 bodies, as they are | RS_Avatar (7 bodies) | Yes | LOCAL | At load | - | **CORE** |
| 1.2 IQM, improved | More than 256 joints, longer arms, hidden parts, a bad-pose fix | RS_Avatar (6 bodies), the hands | Yes | LOCAL | - | - | **CORE** |
| 1.3 FBX | One mesh of an FBX file, with its animation and its own maps | Written for VRealms | Yes | LOCAL | At load. A 39,000-line library | 1.2 | **KEEP** |
| 1.4 glTF | Models from Blender. No bones yet | Written for ZelDOOM | Yes | LOCAL | At load. A 7,000-line library | - | **KEEP**, **broken**: §1.4 |
| 1.5 Quake 1 models | `.mdl`, with Quake's own colours | No caller found: no mod I may read ships one | Yes | LOCAL | At load | - | **KEEP**, small |
| 1.6 Moving parts | One part of a model moves, hides or blends on its own | RS_Avatar, gun packs | When asked | LOCAL | Per part | - | **CORE** |
| 2 New words in `MODELDEF` | Where the hand holds it, what it turns about, copy another block | Gun packs | - | LOCAL | None | - | **KEEP** |
| 3 Asking where a model is | Script gets a point on the drawn model | No caller found in the engine or the three mods | When asked | **RISK**, §3 | Small | - | **KEEP**, with a warning |
| 4.1 DDS straight to the card | Packed pictures stay packed | Selaco, any mod that ships them | Yes | LOCAL | **Less** memory than stock | - | **CORE** |
| 4.2 VTF | Source pictures | RS_Avatar | Yes | LOCAL | At load | - | **CORE** |
| 4.3 Loading in the background | Pictures and models load on other threads | Everybody | Yes | LOCAL | - | Stock has none | **KEEP** |
| 5.1 Hearing from your head and hands | Turn your head and the sound turns | Everybody in VR | Yes | LOCAL | Small | - | **CORE** |
| 5.2 A sound you can hold on to | Script can change or stop one sound | Selaco | When asked | LOCAL, §5 | None | - | **KEEP** |
| 5.3 World pitch | Slow motion slows the sound | No caller found in the engine or the three mods | When asked | LOCAL | Small | - | **KEEP** |
| 5.4 Quiet loops cost less | Waiting sounds are tried less often | Everybody | Yes | LOCAL | **Saves** time | `sim_sndindex` (`13`) | **KEEP** |
| 5.5 Background sounds | A sound nobody can hear does not play | Maps with them | Yes | SYNCED | Saves time | - | **KEEP** |
| 6.1 Selaco's map lighting | Its baked light and lamps | Selaco | Only on such a map | LOCAL | At load | - | **MOVE OUT** (**O**) |
| 6.2 Eternity maps | Its portals and lifts | Heartland | Only on such a map | SYNCED | None | - | **KEEP** (**Q**) |
| 6.3 Walls that stop some things only | A line blocks the actors a mapper picks | Selaco's maps | When a map asks | SYNCED | None | - | **KEEP** |
| 6.4 Which build of a mod is this? | The log shows each file's size and date | You | Yes | LOCAL | None | - | **KEEP** |
| 8 Machine-made leftovers | A copy of files the build makes itself | The build picks it up by mistake, §8 | - | - | - | The build's own | **CUT?** (**AJ**) |

---

## 1. Models

### 1.1 Source models

A Source model is three files that must agree: `.mdl`, `.vvd`, `.vtx`. REMA reads versions 44 to 49 (`models_studio.cpp:99`), checks them against each other, and says in red which one is wrong. It draws the body in its rest pose and lets
the VR rig move it. It does **not** play the model's own animations, and shows only the first choice of each swappable part (`model_studio.h:31-33`). A `.vtf` picture beside the model is found by itself (`model.cpp:113`).

### 1.2 IQM

The skeleton format REMA's bodies and hands use. Four things were added:

- Joint numbers above 255, for the Slayer's 924 joints (`models_iqm.cpp:422-426`). The file must be written by REMA's own exporter.
- Longer or shorter bones without skewing the hand on the end.
- Parts that can be hidden or blended.
- A real stock bug fixed: asking for a bone could throw the whole model sideways or make it a hundred times too large.

### 1.3 FBX

`Model 0 "hand.fbx:MeshName"` picks one mesh from the file (`model.cpp:166-182`). Its animation, joint names and picture maps come with it. Under the skin it becomes an IQM, so everything in 1.2 works on it (`model_fbx.h:15-18`).

### 1.4 glTF: the crash

**Seen.** With normal settings, the first time a glTF model is about to be drawn the game stops with:

`LoadGeometry(FileData) is not implemented for: models/cube.glb`

- **Why.** Models are handed to a helper thread to load (`gl_texture_thread_models`, on). When it comes back, the engine calls a step that glTF never got (`vk_renderdevice.cpp:1245`, `model.cpp:78-81`).
- **With that setting off, the model draws correctly.** Also seen.
- OBJ and voxels do not crash, because they never tell the helper where their file is, so it leaves them alone (`vk_renderdevice.cpp:929`).
- **Source models are safe by accident.** They store that number in a second box of the same name (`model_studio.h:190`), so the engine looks in the first one and finds it empty (`model.h:457`). Tidy that line away and every Garry's Mod body crashes the same way.
- **Still so on `main` today.** Fix list **36**.

What glTF does when it works: any number of parts, pictures inside the file. No bones and no animation yet (`model_gltf.h:10-12`).

### 1.6 Moving parts

Every part of an MD3 keeps its own name, frame and place now (`models_md3.cpp:156-161`). That is what lets a slide move while the gun stays still. Report `03` has the hand side.

**Most of `models.cpp` is not model loading.** Stock's is 1,307 lines; REMA's is 6,259. The rest is the VR gun: where it sits in the hand, whose hand is drawn, the bench. Reports `03` and `07` have that. It wants its own file one day. That is tidying, not a fault.

## 2. New words in `MODELDEF`

| Word | What it does | Line in `models.cpp` |
|---|---|---|
| `Inherits <class>` | Start from another class's block, change what you list | 5268 |
| `PivotOffset x y z` | The point the model turns about | 5331 |
| `Grip x y z` | The point of the model that is in your hand | 5342 |
| `GuardPlate` + 11 numbers | The part of a shield that blocks | 5354 |
| `PlacementCVars <prefix>` | A mod's own sliders move the model live | 5386 |
| `HandAngleOffset`, `HandPitchOffset`, `HandRollOffset` | Save what the hand sliders found | 5409, 5414, 5419 |
| `FollowMainHand`, `FollowOffhand`, `FollowBody` | Ride a hand or the body | 5429, 5433, 5678 |
| `UseHandOffsets` | Also listen to the hand sliders | 5682 |
| `IgnoreSkinAlpha` | The picture's see-through part is data, not holes | 5686 |
| `NoAutoReverse` | The model has its own left and right. Do not mirror it | 5690 |
| `NoPixelStretch` | Do not squash when it tilts | 5694 |
| `SunShading` | Accepted and ignored. A note for Selaco's light baker | 5699 |

An ordinary mod that uses none of them loads as before.

## 3. Asking where, and how big, a model is

**How big: `Level.GetModelBoundsHint` (`doombase.zs:1609`). RISK.** For MD3 and MD2 the size is measured when the shape is loaded, and the shape is loaded when the model is first drawn (`models_md3.cpp:275-281`, `:293`). Before that the answer is "not found". **Seen:**

| Asked | MD3 | glTF |
|---|---|---|
| Tic 10, never drawn | Not found | 27.71 |
| Tic 50, after it was drawn | 27.71 | 27.71 |

So if your friend has looked at the gun and you have not, a script gets two answers. Used to size a picture it does no harm. Used to place or spawn something in the game it puts two players out of step. Nothing in its notes says so
(`doombase.zs:1599-1609`). It will also fail alone, the first time a thing is seen: a holster scaled by it would use the wrong size until the gun has been on screen. **Fix:** load the shape when somebody asks. Fix list **37**.

**Where: `Actor.ModelPointToWorld` and its family (`actor.zs:3159`). RISK if used for game rules.** The answer is taken from the picture between two tics (`models.cpp:981`), and from your live controller if the model is in a hand. The example in the engine's own notes moves the gun with
it (`models.cpp:955-959`). In a netgame that example would put players out of step. For a point on a hand that everyone agrees about, use the pawn's own hand position (report `05`).

`FreezeFollowHand`, `CaptureHandHold`, `ReleaseHandHold` and `HasHandHold` do say they are for this PC only (`actor.zs:2624-2640`).

## 4. Pictures

- **DDS (4.1).** Stock unpacks DDS files before sending them to the card. REMA sends BC1, BC3 and BC7 as they are, with their smaller copies (`ddstexture.cpp:317-331`). A quarter of the memory or less. `gl_texture_quality` starts them at a smaller copy, for weak cards. It is in the menu.
- **VTF (4.2).** All of Source's common kinds (`vtftexture.cpp:66-87`). The see-through part counts only if the material file beside it says so (`vtftexture.cpp:246`). Animated ones show the first frame.
- **`WeaponSprite`** in a `TEXTURES` lump gives a sprite new offsets and size without rebuilding it (`texturemanager.cpp:764`). From Selaco.
- **`TexMan.FindTextures`** finds pictures by part of their name (`texturemanager.cpp:150`). From Selaco.
- **A real crash fixed.** With background loading on, two threads could spoil each other's memory: 1 start in 10 died with no message (`src/common/textures/image.cpp:71`, and the note above it). A lock stops it.
- Your model skins can be DDS and VTF now. Stock never looked for them beside a model.

## 5. Sound

- **Your head and hands (5.1).** In VR you hear from where your head is, tilted as it is, and your gun sounds from its hand (`rs_vrsound.cpp`). Headphone surround turns itself on in VR (`oalsound.cpp:679`). `rs_vrsound` turns the first part off. No menu row found.
- **A sound you can hold on to (5.2).** `StartSound` gives back a `SoundHandle`. Set its volume or pitch, or stop it. Two warnings: its number differs between PCs, and a saved game loads it as "gone". `IsPlaying` may be asked from game code, because Selaco does, **and that is a netplay danger the
  engine's own notes admit** (`wadsrc/static/zscript/engine/base.zs:1063-1071`). It goes back to safe when Selaco goes.
- **World pitch (5.3).** `S_SetWorldPitch(0.5)` slows every sound of the world, and leaves your own gun alone (`doombase.zs:225-233`). This PC only.
- **Quiet loops (5.4).** Doom tries every waiting sound every frame. On Abandon that was 2,914 sounds and 80 ms a frame (`s_sound.cpp:1759-1762`). REMA tries each every 8 tics, and at most 64 a tic (`s_sound.cpp:1765`, `:1769`). A hum may come back up to 1.3 seconds late.
- **Background sounds (5.5).** A map's hums and birds stop when every player is out of earshot and start when one comes back (`s_advsound.cpp:1893-1901`). It looks at all players, so all PCs agree. A map can say "always" with `user_alwaysPlay`.
- **`S_StartSoundAt`** can set a pitch now. **`A_StartSoundEffect`** plays a sound through a named echo chain (`10` §7).

## 6. Maps and files

- **Selaco's light (6.1).** Loads by itself when a map carries its mark (`maploader.cpp:3370`). `-disablelightmaps` turns it off. About 500 lines here. Goes with **O**.
- **Eternity (6.2).** The new keys are read only in an Eternity map (`udmf.cpp`). One rule reaches the shared code: a wall picture whose name starts with `-` is "no picture", and only there (`maploader.cpp:147-149`).
- **`blockbits` (6.3)** on a line stops only actors whose `lineBlockBits` share a bit (`udmf.cpp:1128-1131`). Safe online: it is part of the map.
- **The log (6.4)** says `adding mod.pk3, 27 lumps [size, built date]` (`filesystem.cpp:449-451`). Good. It settles which build a log came from.
- **A fault in stock fixed for netplay.** Files the engine makes in memory carried a random "optional" mark, so one PC could refuse the other for a mod they both had (`src/common/filesystem/include/resourcefile.h`).

## 7. What looks wrong, worst first

1. **glTF models stop the game** (§1.4). Seen. On `main` too.
2. **`GetModelBoundsHint` answers differently on two PCs** (§3). Seen.
3. **Source models are one tidy-up away from the glTF crash** (§1.4).
4. **The engine's notes show `ModelPointToWorld` moving a real thing** (§3).
5. **80 of the 83 documents the code points at are not in the repo.** 439 comments send the reader to them, such as `docs/FBX_LOADER.md` and `Engine docs/SMOKE_VOLUME_PLAN.md`. Seven are still in the history. A stranger, or the next AI, cannot follow them.

## 8. Doubles and leftovers

| Cut line | What | Size |
|---|---|---|
| **AJ** | `src/gamedata/xlat/xlat_parser.c`, `.h` and `.out` | 3,887 lines |

The build makes its own copy of these (`src/CMakeLists.txt:635-637`). I made them again from the source file here: the same, apart from spaces. **They are also a trap.** They sit beside the file that includes them (`src/gamedata/xlat/parse_xlat.cpp:141`), so the compiler takes the
**committed** copy and not the one it just made (tried here). Change the source file and nothing happens. Deleting the three fixes that. Stock does not have them.

Nothing else here is dead. The big libraries (FBX, glTF) have one user each, and are the price of opening those files.

## 9. Not settled

| Question | What would settle it |
|---|---|
| Does any game of yours ship a glTF today? | Search the game repos for `.glb`. If one does, it only runs with `gl_texture_thread_models 0` |
| Do the gun packs use `GetModelBoundsHint` in the game or only for looks? | Search them. They were not read |
| Where are the 80 documents? | Not in `UZDXREMA`, which was looked at. Perhaps in an older engine folder |
| Does a newer Source model (version 49 with `$includemodel`) load? | One try |
