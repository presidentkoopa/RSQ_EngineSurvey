# 17 — Particles, VisualThinkers, decals and screen effects

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; a GZDoom 4.14.2 base plus a VR layer).
Read-only. Every `path:line` is repo-relative at that tag. Paths that start with `QuestZDoom:` are in the
wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3` (the Quest native OpenXR layer and launcher
assets); paths with no prefix are in the engine repo.

**The question:** what visual effects can a mod make on a stock QZD 17.3 install without models, how many can
it afford on a Quest, and where are the limits?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works with
mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it; the
missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour claims
(what a flag does, what happens at a cap) were established by source reading. Costs are "from the code, not
measured".

**Already covered elsewhere, linked and not repeated:** particle and VisualThinker overview and decals on
models in `12_MODEL_LOOKS` §13 and §14; material and post-process shaders in `12_MODEL_LOOKS` §7 and §12;
dynamic lights in `12_MODEL_LOOKS` §8; VisualThinkers under time freeze in `10_TIME` §2 and §3; quake as
haptics in `99_OVERLOOKED` §1a; TERRAIN splashes in `20_MAPS_LEVELS` §17; sector light specials in
`20_MAPS_LEVELS` §4 and §5.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Plain colored particles from an actor (`A_SpawnParticle`) | EXISTS | S each | §3 |
| 2 | Textured, styled, rolling particles (`A_SpawnParticleEx`, `Level.SpawnParticle`) | EXISTS | S each, M in crowds | §3 |
| 3 | More live particles than the pool | **WALL** at 65535 (hard); 4000 is the cvar default | n/a | §3.4 |
| 4 | Particles that collide, bounce, or are saved | **WALL** | n/a | §3.5 |
| 5 | Particle with a material shader | EXISTS (`SPF_ALLOWSHADERS`, textured only) | M | §3.3 |
| 6 | Scripted sprite with its own `Tick` (`VisualThinker`) | EXISTS | S-M each | §4 |
| 7 | VisualThinker lying flat on a floor or wall | **WALL** (flat and wall sprite modes need an actor) | n/a | §4.5 |
| 8 | Bullet puffs, blood, smoke trails, rail trails, sparks | EXISTS | S-M | §5 |
| 9 | Rocket and grenade particle trails | EXISTS but **off by default** in this fork (`cl_rockettrails` 2) | S | §5.3 |
| 10 | Debris, gibs, shatter, ice chunks | EXISTS (all spawn actors) | M (24+ actors a burst) | §5.6 |
| 11 | Level lightning from script | EXISTS (`Level.ForceLightning`) | S | §5.7 |
| 12 | Wall decals from DECALDEF | EXISTS; live cap is **19 by default** (`cl_maxdecals` 20) | S each | §6 |
| 13 | Decals that ignore `cl_maxdecals` | HACK (a `Decal` actor subclass makes permanent decals) | S each, never evicted | §6.5 |
| 14 | Decals on floors and ceilings | **WALL**; flat-sprite actor is the substitute | n/a | §6.6 |
| 15 | Decals on two-sided middle textures | **WALL** | n/a | §6.4 |
| 16 | Camera shake in VR (`A_Quake`, `A_QuakeEx`) | EXISTS in code, **zero by default** (`r_quakeintensity` 0) | S | §7.1 |
| 17 | Screen flash from script in VR (`A_SetBlend`) | EXISTS, drawn across the whole eye | S | §7.2 |
| 18 | Pain, pickup, powerup and underwater tints in VR | EXISTS in code, **all four scaled to zero by default** | S | §7.2 |
| 19 | Full-eye tint from a ui hook (`Screen.Dim` in `RenderOverlay`) | BUILDABLE (every `Dim` is sent full-eye in VR) | S | §7.3 |
| 20 | Zoom (`A_ZoomFactor`) visible in the headset | **WALL** (OpenXR projection ignores FOV) | n/a | §7.4 |
| 21 | Crosshair (`A_SetCrosshair`) in the headset | **WALL** (crosshair draw returns early in VR) | n/a | §7.4 |
| 22 | Powerup colour maps (`Powerup.Colormap`) in VR | EXISTS, one pass per eye | M | §7.5 |
| 23 | Muzzle brightening with `A_Light1/2` | EXISTS in code, **multiplied by zero by default** (`gl_weaponlight` 0) | S | §8 |
| 24 | Muzzle flash with a short dynamic light | EXISTS; needs `gl_lights`, default off | M | §8 |
| 25 | A beam, rope or ribbon primitive | **WALL**; three stock builds | S-L | §9 |

---

## 1. Ten facts that shape the whole area

1. **Every particle and every VisualThinker is its own draw call, in the sorted translucent pass, once per
   eye.** `HWDrawInfo::AddSprite` sends any sprite with no actor to the translucent list
   (`src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:141-152`), each one issues one four-vertex draw
   (`src/rendering/hwrenderer/scene/hw_sprites.cpp:297`), which is one `glDrawArrays`
   (`src/common/rendering/gl/gl_renderstate.cpp:428-437`), and the whole scene is processed again for each
   eye (`src/rendering/hwrenderer/hw_entrypoint.cpp:146-210`). There is no batching.
2. **Particles live in a fixed pool.** The pool size is `r_maxparticles`, cvar default 4000, clamped to
   100..65535 (`src/g_cvars.cpp:125-132`). 65535 is a hard limit because pool links are 16-bit
   (`src/playsim/p_effect.h:98`, `:106`). At the cap a new particle is dropped unless it asks to replace
   the oldest (`src/playsim/p_effect.cpp:137-144`).
3. **Particles are local eye candy.** They are not saved (search: `grep -n "article" src/p_saveg.cpp`
   gives 0 hits), they do not collide (`P_ThinkParticles`, `p_effect.cpp:284-345`, has no floor, wall or
   actor test), and script cannot read one back (no accessor is declared; `Level.SpawnParticle` returns
   nothing, `wadsrc/static/zscript/doombase.zs:560`).
4. **A VisualThinker is a real thinker object, not a pool slot.** It is created with `CreateThinker`
   (`p_effect.cpp:1056`), it is saved (`p_effect.cpp:1350-1383`), and it has a script-overridable `Tick`
   (`wadsrc/static/zscript/doombase.zs:189`). The engine sets no cap on their number
   (`p_effect.cpp:1039-1069` has no count check).
5. **A decal belongs to one wall side.** The owner is a `side_t` pointer
   (`src/playsim/a_sharedglobal.h:53`). No floor, ceiling, actor or model decals exist.
6. **This fork ships with most screen feedback turned down to nothing.** Source defaults:
   `r_quakeintensity` 0 (`src/rendering/r_utility.cpp:116`), `blood_fade_scalar`, `pickup_fade_scalar`,
   `powerup_fade_scalar` and `underwater_fade_scalar` all 0 (`src/rendering/2d/v_blend.cpp:58-61`),
   `gl_weaponlight` 0 (`src/rendering/hwrenderer/scene/hw_lighting.cpp:37`), `cl_maxdecals` 20
   (`src/g_cvars.cpp:102`), `cl_rockettrails` 2 (`p_effect.cpp:61`), `gl_lights` off
   (`src/g_cvars.cpp:76`). The stock Quest command line sets none of them
   (`QuestZDoom:assets/commandline.txt:1`), nor do the six launcher profiles (for example
   `QuestZDoom:assets/profiles/commandline_Doom.txt:1`). Search: `grep -rn` for each of these cvar names
   over the engine `src`, `mobile` and `wadsrc`, the wrapper's `QzDoom`, `java` and `assets`, and the two
   bundled mods finds only the definitions, the readers and the options-menu entries; none has a mobile
   `#ifdef` and nothing assigns them. A mod must look right with all of these at default.
7. **Sprites face the centre of the head, not each eye.** The facing angle is computed from
   `CenterEyePos` (`hw_sprites.cpp:594`, `:449-460`), which is stored before the per-eye shift
   (`src/rendering/r_utility.cpp:1236`; shift at `hw_entrypoint.cpp:182`). Both eyes get the same quad, so
   a billboard has stable depth.
8. **In VR, `gl_billboard_faces_camera` defaults true** (`hw_sprites.cpp:93`) and it wins over the
   per-particle face-camera flags (`hw_sprites.cpp:415-418`). `SPF_FACECAMERA` and `SPF_NOFACECAMERA` only
   matter if the player turns that cvar off.
9. **The built-in effects that look like particles mostly spawn actors.** Puffs, blood, smoke trails,
   debris, gibs and ice shards are `Spawn` calls (§5). The `cl_` cvars hide the actor rather than skip it
   (for example `src/playsim/p_mobj.cpp:6499`), so the tick cost stays.
10. **The Quest build is the GL renderer by default.** `vid_preferbackend` defaults 0
    (`src/common/rendering/v_video.cpp:97`); the mobile video code only builds the GLES renderer when it is
    2 (`src/posix/nosdl/glvideo.cpp:118-136`). Both backends draw a sprite with one `glDrawArrays`
    (`gl_renderstate.cpp:428-437`; `src/common/rendering/gles/gles_renderstate.cpp:542-549`).

---

## 2. The full surface

How each list was made is stated above its table so it can be re-run.

### 2.1 Particle spawn functions

List method: `grep -rn "SpawnParticle" wadsrc/static/zscript src`.

| Function | Declared | Native |
|---|---|---|
| `Actor.A_SpawnParticle(color1, flags, lifetime, size, angle, xoff, yoff, zoff, velx, vely, velz, accelx, accely, accelz, startalphaf, fadestepf, sizestep)` | `wadsrc/static/zscript/actors/actor.zs:1225` | `src/playsim/p_actionfunctions.cpp:1651-1704` |
| `Actor.A_SpawnParticleEx(color1, texture, style, flags, lifetime, size, angle, xoff..zoff, velx..velz, accelx..accelz, startalphaf, fadestepf, sizestep, startroll, rollvel, rollacc)` | `actor.zs:1226` | `p_actionfunctions.cpp:1706-1774` |
| `LevelLocals.SpawnParticle(FSpawnParticleParams p)` | `wadsrc/static/zscript/doombase.zs:560` | `src/scripting/vmthunks_actors.cpp:2280-2295` |
| ACS `SpawnParticle` (`ACSF_SpawnParticle`) | n/a | `src/playsim/p_acs.cpp:6539-6570` |
| C++ core `P_SpawnParticle` | `src/playsim/p_effect.h:143` | `src/playsim/p_effect.cpp:347-375` |

Defaults of the two action functions (all from the declarations at `actor.zs:1225-1226`): `flags` 0,
`lifetime` `TICRATE`, `size` 1, every offset, velocity and acceleration 0, `startalphaf` 1, `fadestepf` -1,
`sizestep` 0, and for the `Ex` form `style` `STYLE_None`, `startroll`, `rollvel`, `rollacc` 0.

### 2.2 `FSpawnParticleParams`

List method: the struct at `doombase.zs:382-403`, the native struct at `p_effect.h:120-141`, and the field
exports at `vmthunks_actors.cpp:2264-2278`. The struct is sized from the native one
(`src/scripting/thingdef_data.cpp:852-854`).

| ZScript field | Declared | Native field | Export | What `P_SpawnParticle` does with it |
|---|---|---|---|---|
| `Color color1` | `doombase.zs:384` | `color`, `p_effect.h:122` | `vmthunks_actors.cpp:2264` | stored through the palette-match cache (`p_effect.cpp:357`, `:249-262`) |
| `TextureID texture` | `doombase.zs:385` | `p_effect.h:123` | `vmthunks_actors.cpp:2265` | stored (`p_effect.cpp:364`); invalid means a plain particle |
| `int style` | `doombase.zs:386` | `p_effect.h:124` | `vmthunks_actors.cpp:2266` | cast to `ERenderStyle` with **no range check** (`vmthunks_actors.cpp:2285`) |
| `int flags` | `doombase.zs:387` | `p_effect.h:125` | `vmthunks_actors.cpp:2267` | `SPF_` bits (§2.3); stored in a 16-bit field (`p_effect.h:99`) |
| `int lifetime` | `doombase.zs:388` | `p_effect.h:126` | `vmthunks_actors.cpp:2268` | time to live in tics (`p_effect.cpp:361`) |
| `double size` | `doombase.zs:390` | `p_effect.h:128` | `vmthunks_actors.cpp:2269` | size (§3.2 for units) |
| `double sizestep` | `doombase.zs:391` | `p_effect.h:129` | `vmthunks_actors.cpp:2270` | added to size every tic (`p_effect.cpp:304`) |
| `Vector3 pos` | `doombase.zs:393` | `p_effect.h:131` | `vmthunks_actors.cpp:2271` | absolute world position (`p_effect.cpp:354`) |
| `Vector3 vel` | `doombase.zs:394` | `p_effect.h:132` | `vmthunks_actors.cpp:2272` | units per tic, stored as float (`p_effect.cpp:355`) |
| `Vector3 accel` | `doombase.zs:395` | `p_effect.h:133` | `vmthunks_actors.cpp:2273` | added to velocity every tic (`p_effect.cpp:316`) |
| `double startalpha` | `doombase.zs:397` | `p_effect.h:135` | `vmthunks_actors.cpp:2274` | start alpha (`p_effect.cpp:358`); not clamped on this route |
| `double fadestep` | `doombase.zs:398` | `p_effect.h:136` | `vmthunks_actors.cpp:2275` | subtracted from alpha every tic (`p_effect.cpp:303`); see the rule below |
| `double startroll` | `doombase.zs:400` | `p_effect.h:138` | `vmthunks_actors.cpp:2276` | degrees (`p_effect.cpp:366`) |
| `double rollvel` | `doombase.zs:401` | `p_effect.h:139` | `vmthunks_actors.cpp:2277` | degrees per tic, only applied with `SPF_ROLL` (`p_effect.cpp:318-322`) |
| `double rollacc` | `doombase.zs:402` | `p_effect.h:140` | `vmthunks_actors.cpp:2278` | added to `rollvel` every tic with `SPF_ROLL` (`p_effect.cpp:321`) |

**The fade rule** (`p_effect.cpp:359-360`): if `fadestep` is negative and `SPF_NEGATIVE_FADESTEP` is not
set, or if it is -1 or lower in any case, the engine uses `1 / lifetime` (`FADEFROMTTL`, `p_effect.cpp:70`).
Otherwise the value is used as given. So 0 means "never fade", and a negative step with
`SPF_NEGATIVE_FADESTEP` makes alpha rise.

**The thunk applies no defaults and no clamps** (`vmthunks_actors.cpp:2282-2286`). The two action functions
do: they clamp start alpha to 0..1 (`p_actionfunctions.cpp:1672`, `:1732`), take the absolute size
(`:1674`, `:1735`), spawn nothing when `lifetime` is 0 (`:1675`, `:1736`), and the `Ex` form turns an
out-of-range style into `STYLE_None` (`:1766-1769`). With `Level.SpawnParticle`, set every field yourself.
A particle whose size is 0 or whose lifetime is 0 is freed on its first tic (`p_effect.cpp:305-309`).

### 2.3 `SPF_` flags

List method: the enum at `wadsrc/static/zscript/constants.zs:716-733` (mirror of `p_effect.h:64-82`), then
`grep -rno "SPF_[A-Z_]*" src --include=*.cpp` to find every reader.

| Flag | Value | Declared | What reads it |
|---|---|---|---|
| `SPF_FULLBRIGHT` | 1<<0 | `constants.zs:716` | renderer: light level 255 and no sector light colour (`hw_sprites.cpp:1463`, `:1492-1497`) |
| `SPF_RELPOS` | 1<<1 | `constants.zs:717` | action functions only: offsets rotate with `angle` (`p_actionfunctions.cpp:1684-1690`) |
| `SPF_RELVEL` | 1<<2 | `constants.zs:718` | action functions only (`p_actionfunctions.cpp:1691-1695`) |
| `SPF_RELACCEL` | 1<<3 | `constants.zs:719` | action functions only (`p_actionfunctions.cpp:1696-1700`) |
| `SPF_RELANG` | 1<<4 | `constants.zs:720` | action functions only: adds the actor's yaw to `angle` (`p_actionfunctions.cpp:1677`) |
| `SPF_NOTIMEFREEZE` | 1<<5 | `constants.zs:721` | playsim: keeps thinking while the level is frozen (`p_effect.cpp:292`); renderer keeps interpolating (`hw_sprites.cpp:1513`) |
| `SPF_ROLL` | 1<<6 | `constants.zs:722` | playsim advances roll (`p_effect.cpp:318-322`); renderer applies it (`hw_sprites.cpp:422`, `:1590-1594`) |
| `SPF_REPLACE` | 1<<7 | `constants.zs:723` | allocation: at a full pool, free the oldest particle and take its slot (`p_effect.cpp:350`, `:140-144`) |
| `SPF_NO_XY_BILLBOARD` | 1<<8 | `constants.zs:724` | renderer: do not tilt with view pitch (`hw_sprites.cpp:411`) |
| `SPF_LOCAL_ANIM` | 1<<9 | `constants.zs:725` | animated texture starts at frame 0 for this particle (`p_effect.cpp:370-373`; `hw_sprites.cpp:1530`, `:1549-1552`) |
| `SPF_NEGATIVE_FADESTEP` | 1<<10 | `constants.zs:726` | spawn: accept a negative fade step (`p_effect.cpp:359`) |
| `SPF_FACECAMERA` | 1<<11 | `constants.zs:727` | renderer, textured particles only, and only when `gl_billboard_faces_camera` is off (`hw_sprites.cpp:415-418`) |
| `SPF_NOFACECAMERA` | 1<<12 | `constants.zs:728` | same expression (`hw_sprites.cpp:418`); cancels `SPF_FACECAMERA` |
| `SPF_ROLLCENTER` | 1<<13 | `constants.zs:729` | renderer: roll about the quad centre, not the offset point (`hw_sprites.cpp:431`) |
| `SPF_STRETCHPIXELS` | 1<<14 | `constants.zs:730` | VisualThinker only: skip the pixel-ratio correction on rolled sprites (`hw_sprites.cpp:1676-1681`) |
| `SPF_ALLOWSHADERS` | 1<<15 | `constants.zs:731` | renderer: let the texture's material shader run (`hw_sprites.cpp:1455`, used at `:238`) |
| `SPF_RELATIVE` | bits 1-4 | `constants.zs:733` | shorthand for the four `REL` flags |

The four `REL` flags do nothing with `Level.SpawnParticle`: the thunk never looks at them
(`vmthunks_actors.cpp:2280-2287`).

### 2.4 `VisualThinker`

List method: every line of `wadsrc/static/zscript/visualthinker.zs:1-89`, matched to the exports at
`p_effect.cpp:1385-1401` and the native class at `src/playsim/p_visualthinker.h:31-74`.

| Member | Declared | Native side | Notes |
|---|---|---|---|
| `Vector3 Pos` | `visualthinker.zs:3` | `PT.Pos`, `p_effect.cpp:1387` | world position |
| `Vector3 Prev` | `visualthinker.zs:4` | `p_effect.cpp:1395` | last tic's position, used for interpolation |
| `FVector3 Vel` | `visualthinker.zs:5` | `PT.Vel`, `p_effect.cpp:1388` | units per tic; added by the native `Tick` |
| `Vector2 Scale` | `visualthinker.zs:6` | `p_effect.cpp:1396` | sprite scale; in particle mode `Scale.X` is the particle size (`hw_sprites.cpp:1535`) |
| `Vector2 Offset` | `visualthinker.zs:7` | `p_effect.cpp:1397` | sprite offset, sign set by the flip-offset flags (`p_effect.cpp:1329-1335`) |
| `float Roll` | `visualthinker.zs:8` | `PT.Roll`, `p_effect.cpp:1389` | degrees; drawn only with `SPF_ROLL` in `Flags` (`hw_sprites.cpp:1663-1664`) |
| `float PrevRoll` | `visualthinker.zs:9` | `p_effect.cpp:1398` | for interpolation |
| `float Alpha` | `visualthinker.zs:10` | `PT.alpha`, `p_effect.cpp:1390` | not drawn at 0 or below (`hw_sprites.cpp:1445-1446`) |
| `TextureID Texture` | `visualthinker.zs:11` | `PT.texture`, `p_effect.cpp:1391` | an invalid texture destroys the thinker on its next tick unless it is in particle mode (`p_effect.cpp:1134-1149`) |
| `TranslationID Translation` | `visualthinker.zs:12` | `p_effect.cpp:1399` | passed to the material (`hw_sprites.cpp:1637`, `:238`) |
| `int16 LightLevel` | `visualthinker.zs:13` | `p_effect.cpp:1400` | -1 means use the sector's (`p_effect.cpp:1189-1202`) |
| `uint16 Flags` | `visualthinker.zs:15` | `PT.flags`, `p_effect.cpp:1392` | `SPF_` bits |
| `int VisualThinkerFlags` | `visualthinker.zs:16` | `flags`, `p_effect.cpp:1393` | `VTF_` bits |
| `bFlipOffsetX` | `visualthinker.zs:18` | bit 0, `p_visualthinker.h:17` | flips the X offset sign |
| `bFlipOffsetY` | `visualthinker.zs:19` | bit 1, `p_visualthinker.h:18` | flips the Y offset sign |
| `bXFlip` | `visualthinker.zs:20` | bit 2, `p_visualthinker.h:19` | mirrors the sprite (`hw_sprites.cpp:1682-1686`) |
| `bYFlip` | `visualthinker.zs:21` | bit 3, `p_visualthinker.h:20` | flips vertically (`hw_sprites.cpp:1687`) |
| `bDontInterpolate` | `visualthinker.zs:22` | bit 4, `p_visualthinker.h:21` | draw at the tic position (`p_effect.cpp:1206`, `:1215`) |
| `bAddLightLevel` | `visualthinker.zs:23` | bit 5, `p_visualthinker.h:22` | `LightLevel` is added to the sector light (`p_effect.cpp:1193-1196`) |
| `Color scolor` | `visualthinker.zs:25` | `PT.color`, `p_effect.cpp:1386` | tint; becomes the object colour (`hw_sprites.cpp:1508`, `:186-193`); default white (`p_effect.cpp:1009`) |
| `Sector CurSector` | `visualthinker.zs:27` | `p_effect.cpp:1401` | may be null until `UpdateSector` runs |
| `virtual void BeginPlay()` | `visualthinker.zs:29` | called from `NewVisualThinker` (`p_effect.cpp:1059-1066`) | destroying yourself here makes the spawn return null |
| `void SetTranslation(Name)` | `visualthinker.zs:31` | `p_effect.cpp:1222-1252` | a TRNSLATE name; unknown names are ignored silently; `''` clears |
| `clearscope ERenderStyle GetRenderStyle()` | `visualthinker.zs:32` | `p_effect.cpp:1313-1327` | |
| `void SetRenderStyle(int)` | `visualthinker.zs:33` | `p_effect.cpp:1296-1311` | see the gotcha in §4.3 |
| `bool IsFrozen()` | `visualthinker.zs:34` | `p_effect.cpp:1280-1294` | level frozen and `SPF_NOTIMEFREEZE` not set |
| `protected void UpdateSector()` | `visualthinker.zs:36` | `p_effect.cpp:1086-1101` | call after moving `Pos` yourself |
| `protected void UpdateSpriteInfo()` | `visualthinker.zs:37` | `p_effect.cpp:1111-1132` | restarts a `SPF_LOCAL_ANIM` animation when `Texture` changed |
| `static VisualThinker Spawn(type, tex, pos, vel, alpha, flags, roll, scale, offset, style, trans, VisualThinkerFlags)` | `visualthinker.zs:39-62` | script; calls `Level.SpawnVisualThinker` | |
| `int GetParticleType()` | `visualthinker.zs:64` | `p_effect.cpp:1254-1278` | |
| `void SetParticleType(EParticleStyle)` | `visualthinker.zs:66-83` | script | switches to particle mode |
| `void DisableParticle()` | `visualthinker.zs:85-88` | script | back to sprite mode |
| `LevelLocals.SpawnVisualThinker(Class<VisualThinker>)` | `doombase.zs:561` | `p_effect.cpp:1103-1109` | |
| Inherited: `virtual Tick()`, `virtual PostBeginPlay()`, `ChangeStatNum(int)`, `Destroy()` | `doombase.zs:189-192` | native `Tick` at `p_effect.cpp:1140-1187` | |

`VTF_` constants: `constants.zs:1557-1571` (mirror of `p_visualthinker.h:15-29`). `EParticleStyle`
(`PT_DEFAULT` -1, `PT_SQUARE` 0, `PT_ROUND` 1, `PT_SMOOTH` 2): `constants.zs:1573-1579`.

### 2.5 Built-in effect entry points

List method: `grep -n` in `wadsrc/static/zscript/actors/actor.zs` and the stock actor files for each name
in the task list; natives found with `grep -rn` in `src`.

| Name | Declared | Implemented |
|---|---|---|
| `Actor.SpawnPuff(pufftype, pos, hitdir, particledir, updown, flags, victim)` | `actor.zs:787` | `src/playsim/p_mobj.cpp:6314-6409` |
| `Actor.SpawnBlood(pos1, dir, damage)` | `actor.zs:788` | `p_mobj.cpp:6417-6517` |
| `Actor.BloodSplatter(pos, hitangle, axe)` | `actor.zs:789` | `p_mobj.cpp:6526-6611` |
| `Actor.TraceBleed(damage, missile)`, `TraceBleedAngle` | `actor.zs:795-796` | blood wall decals, `src/playsim/p_map.cpp:5357-5436` |
| `Actor.GetBloodType(type)` (virtual), `BloodType` default | `actor.zs:607`, `:449` | property parser `src/scripting/thingdef_properties.cpp:857-880` |
| `Actor.BloodColor`, `BloodTranslation` (readonly) | `actor.zs:257-258` | property `thingdef_properties.cpp:845-852` |
| `Actor.DrawSplash(count, angle, kind)` | `actor.zs:877` | `src/scripting/vmthunks_actors.cpp:1441-1454`, `p_effect.cpp:550-582` |
| `Actor.HitWater(...)`, `HitFloor()` | `actor.zs:790`, `:722` | TERRAIN splashes; see `20_MAPS_LEVELS` §17 |
| `Actor.fountaincolor` | `actor.zs:248` | read each tic at `src/playsim/dthinker.cpp:137-140`, `p_effect.cpp:503-520` |
| Flags `+ROCKETTRAIL`, `+GRENADETRAIL`, `+VISIBILITYPULSE` | `src/scripting/thingdef_data.cpp:362-363`, `:361` | `p_effect.cpp:445-502`, `p_mobj.cpp:4041-4073`, `:4097` |
| `Actor.RailAttack(FRailParams)` | `actor.zs:737`; struct `doombase.zs:941-959` | `P_RailAttack`, `p_map.cpp:5605-5855` |
| `StateProvider.A_RailAttack(...)` | `wadsrc/static/zscript/actors/inventory/stateprovider.zs:420-465` | script, ends in `RailAttack` |
| `Actor.A_CustomRailgun(...)` | `actor.zs:1213` | `p_actionfunctions.cpp:1171-1272` |
| `RGF_` flags | `constants.zs:246-252` | native names `RAF_`, `src/playsim/p_local.h:386-395` |
| `Actor.A_Explode(...)` | `wadsrc/static/zscript/actors/attacks.zs:702-751` | script |
| `Actor.SpawnTeleportFog(pos, beforeTele, setTarget)`, `A_SetTeleFog`, `TeleFogSourceType`/`TeleFogDestType` | `actor.zs:773`, `:1303`, `:442-443` | `src/playsim/p_teleport.cpp:54-82` |
| `Actor.A_Respawn(flags)` with `RSF_FOG` | `actor.zs:1265`, `constants.zs:165` | `p_actionfunctions.cpp:2124-2127` |
| `Actor.A_SpawnDebris(spawntype, transfer_translation, mult_h, mult_v)` | `actor.zs:1224` | `p_actionfunctions.cpp:1604-1643` |
| `Actor.A_TossGib()` | `wadsrc/static/zscript/actors/strife/strifefunctions.zs:57-72` | script |
| `Actor.A_Burst(chunktype)` | `actor.zs:1260` | `p_actionfunctions.cpp:2001-2051` |
| `Actor.A_FreezeDeath()`, `A_FreezeDeathChunks()`, `A_GenericFreezeDeath()` | `wadsrc/static/zscript/actors/shared/ice.zs:84`, `:121`, `:189` | script |
| `LevelLocals.ForceLightning(mode, tempSound)` | `doombase.zs:538` | `src/playsim/mapthinkers/a_lightning.cpp:301-321` |
| `Inventory.PickupFlash` | `wadsrc/static/zscript/actors/inventory/inventory.zs:27`, `:42` | spawned at `inventory.zs:871-873` |
| `Actor.A_SetBlend(color1, alpha, tics, color2, alpha2)` | `actor.zs:1229` | `p_actionfunctions.cpp:1940-1960` |
| `Actor.A_Quake(...)`, `A_QuakeEx(...)` | `actor.zs:1283-1284` | `p_actionfunctions.cpp:3381-3426` |
| `QF_` flags | `constants.zs:666-679` | `src/playsim/mapthinkers/a_quake.cpp` |
| `Actor.A_Light(n)`, `A_Light0/1/2`, `A_LightInverse` | `actor.zs:780-784` | script; writes `player.extralight` |
| `Weapon.A_ZoomFactor(zoom, flags)`, `A_SetCrosshair(xhair)` | `wadsrc/static/zscript/actors/inventory/weapons.zs:493-512`, `:520-529` | script |
| `Actor.A_AttachLight`, `A_AttachLightDef`, `A_RemoveLight` | `actor.zs:1336-1338` | see `12_MODEL_LOOKS` §8 |

### 2.6 Decal surface

List method: the top-level keyword chain at `src/gamedata/decallib.cpp:299-340`, the `decal` keyword table
at `decallib.cpp:160-181`, and each sub-parser; then `grep -rn -i "decal" wadsrc/static/zscript` and
`grep -rn "StaticCreate\|ShootDecal\|SprayDecal" src` for the spawn routes.

**Top-level DECALDEF blocks** (anything else is a script error, `decallib.cpp:335-338`):

| Keyword | Parser case | Body parser | Syntax |
|---|---|---|---|
| `decal` | `decallib.cpp:303` | `decallib.cpp:361-494` | `decal Name [id] { properties }`; id 1..65535 (`:342-359`) |
| `decalgroup` | `decallib.cpp:307` | `decallib.cpp:496-530` | `decalgroup Name [id] { DecalName weight ... }`; every member must already exist (`:521-525`) |
| `generator` | `decallib.cpp:311` | `decallib.cpp:532-572` | `generator [optional] ActorClass DecalName` or `None`; sets the class default (`:563-566`) |
| `fader` | `decallib.cpp:315` | `decallib.cpp:574-609` | `DecayStart` seconds (`:594`), `DecayTime` seconds (`:599`) |
| `stretcher` | `decallib.cpp:319` | `decallib.cpp:611-660` | `StretchStart` (`:637`), `StretchTime` (`:642`), `GoalX` (`:647`), `GoalY` (`:651`); ignored if neither goal is set (`:626`) |
| `slider` | `decallib.cpp:323` | `decallib.cpp:662-713` | `SlideStart` (`:688`), `SlideTime` (`:693`), `DistY` (`:703`); `DistX` is read and reported unsupported (`:698-702`) |
| `combiner` | `decallib.cpp:327` | `decallib.cpp:759-788` | a list of animator names, all run on the same decal |
| `colorchanger` | `decallib.cpp:331` | `decallib.cpp:715-757` | `FadeStart` (`:737`), `FadeTime` (`:742`), `Color` (`:747`) |

**Properties inside `decal { }`** (table `decallib.cpp:160-181`, cases `:391-491`):

| Keyword | Table line | Case | Effect |
|---|---|---|---|
| `x-scale` | `decallib.cpp:162` | `decallib.cpp:391-393` | horizontal scale |
| `y-scale` | `decallib.cpp:163` | `decallib.cpp:395-397` | vertical scale |
| `pic` | `decallib.cpp:164` | `decallib.cpp:399-407` | texture; any texture name, else a lump in the graphics namespace |
| `solid` | `decallib.cpp:165` | `decallib.cpp:409-411` | style Normal |
| `add` | `decallib.cpp:166` | `decallib.cpp:413-417` | `add <alpha>`: additive |
| `translucent` | `decallib.cpp:167` | `decallib.cpp:419-423` | `translucent <alpha>` |
| `flipx` | `decallib.cpp:168` | `decallib.cpp:425-427` | mirror |
| `flipy` | `decallib.cpp:169` | `decallib.cpp:429-431` | flip |
| `randomflipx` | `decallib.cpp:170` | `decallib.cpp:433-435` | mirror at random per spawn (applied at `:990-994`) |
| `randomflipy` | `decallib.cpp:171` | `decallib.cpp:437-439` | flip at random per spawn |
| `fullbright` | `decallib.cpp:172` | `decallib.cpp:441-443` | ignore sector light (render: `src/rendering/hwrenderer/scene/hw_decal.cpp:398-403`) |
| `fuzzy` | `decallib.cpp:173` | `decallib.cpp:445-447` | style Fuzzy |
| `shade` | `decallib.cpp:174` | `decallib.cpp:449-463` | `shade "rr gg bb"` or `shade BloodDefault`: the picture becomes an alpha mask for one colour |
| `colors` | `decallib.cpp:175` | `decallib.cpp:465-471` | `colors <start> <end>`: a generated translation ramp |
| `animator` | `decallib.cpp:176` | `decallib.cpp:473-480` | name of a fader, stretcher, slider, colorchanger or combiner defined earlier |
| `lowerdecal` | `decallib.cpp:177` | `decallib.cpp:482-485` | a second decal spawned underneath first (`src/playsim/a_decals.cpp:725-736`) |
| `opaqueblood` | `decallib.cpp:178` | `decallib.cpp:487-491` | deprecated spelling of `translatable` |
| `translatable` | `decallib.cpp:179` | `decallib.cpp:487-491` | unshaded decal that takes the caller's translation (`a_decals.cpp:757-762`) |

Defaults of a new `decal` block: scale 1, style Normal, alpha 1, no picture (`decallib.cpp:374-379`).
Redefining a name replaces the old one and repoints its users (`decallib.cpp:844-861`).

**Spawn routes:**

| Route | Declared | Code | Permanent? |
|---|---|---|---|
| Actor `Decal` property / `generator` line | property `src/scripting/thingdef_properties.cpp:975-979`; field `actor.zs:247` | hitscans `p_map.cpp:4975-4999`, `:7472-7493`; missiles hitting a wall `p_mobj.cpp:1631-1678`; rails `p_map.cpp:5817-5820` | no |
| `Actor.A_SprayDecal(name, dist, offset, direction, useBloodColor, decalColor, translation)` | `actor.zs:1315` | `p_actionfunctions.cpp:5121-5137`, `a_decals.cpp:822-860` | no |
| Blood splats on walls | automatic from damage | `p_map.cpp:5357-5436`; gate `cl_bloodsplats` (`p_map.cpp:102`, `:5359`) | no |
| Map-placed `Decal` thing, editor number 9200 | `wadsrc/static/mapinfo/common.txt:82`; class `wadsrc/static/zscript/actors/shared/decal.zs:1-11` | `a_decals.cpp:892-929` | **yes** |
| ACS `SpawnDecal` (`ACSF_SpawnDecal`) | n/a | `p_acs.cpp:5066-5075`; flags `SDF_ABSANGLE`, `SDF_PERMANENT` (`p_acs.cpp:571-572`) | optional |
| Console `spray <decal>` | `src/g_dumpinfo.cpp:124` | net command, `src/d_net.cpp:2483-2486` | no |
| `Actor.GetDecalName()` (read only) | `actor.zs:738` | `a_decals.cpp:944-953` | n/a |

There is no `Level`, `Line` or `Side` decal native. The `Side` struct only carries the flag
`WALLF_NOAUTODECALS` (`wadsrc/static/zscript/mapdata.zs:97`) and a commented-out field (`mapdata.zs:116`).
`DecalBase` is an empty native struct (`doombase.zs:962`), so script cannot build or assign a decal
template; `DecalGenerator` can only be copied between actors.

---

## 3. Particles

### 3.1 What a particle is

One 128-byte record (`p_effect.h:85-104`): subsector, position (double), velocity and acceleration
(float), size and size step, fade step and alpha, time to live, colour, texture, render style, roll with
velocity and acceleration, three 16-bit list links, 16-bit flags and a small animation state.

Each tic (`P_ThinkParticles`, `p_effect.cpp:284-345`, called once per level per tic from
`src/p_tick.cpp:164`):

1. If the level is frozen and the particle lacks `SPF_NOTIMEFREEZE`, skip it (`p_effect.cpp:292-301`).
2. `alpha -= fadestep`, `size += sizestep` (`p_effect.cpp:303-304`).
3. Free it if alpha is 0 or less, time to live runs out, or size is 0 or less (`p_effect.cpp:305-309`).
4. Move by velocity, with line-portal offset; add acceleration to velocity (`p_effect.cpp:312-316`).
5. With `SPF_ROLL`, advance roll (`p_effect.cpp:318-322`).
6. Look up the render subsector for the new position (`p_effect.cpp:324`) and handle sector portals (`:327-342`).

Step 6 is a BSP point lookup per particle per tic. That is the playsim cost of a particle. The ticker
returns early while the game is paused (`p_tick.cpp:96-114`), so particles also stop then.

### 3.2 Size units

The size is not in map units. For a pool particle the renderer builds a square whose half-width is
`size * factor / sqrt(pixelstretch)` (`hw_sprites.cpp:1596-1604`), with factor 1/7 for square, 1.3/7 for
round and 2.5/7 for smooth or textured particles (`:1597-1599`). So a textured particle of `size` 14 is
about 10 map units wide before the pixel-ratio shrink, whatever the texture's own size is: UVs are always
0..1 (`:1571-1572`).

### 3.3 Plain versus textured, and `gl_particles_style`

- A particle with no valid texture uses the player's `gl_particles_style`: 0 square, 1 round, 2 smooth;
  cvar default 0 (`hw_sprites.cpp:91`, `:1531`). Round and smooth use the engine textures
  `glstuff/glpart2.png` and `glstuff/glpart.png` (`hw_sprites.cpp:1543-1560`;
  `src/common/textures/texturemanager.cpp:1250-1251`). Square draws with texturing off
  (`hw_sprites.cpp:239`).
- A particle with a valid texture is always treated as style 2 (`hw_sprites.cpp:1529-1531`). Its
  translation is forced to none (`:1569`). The texture is fetched with animation on, so an
  ANIMDEFS-animated texture plays in global time (`:1574`); `SPF_LOCAL_ANIM` makes it start from its first
  frame per particle (`p_effect.cpp:370-373`; `hw_sprites.cpp:1549-1552`).
- Render style: `STYLE_None` means Translucent; anything else is used as given (`hw_sprites.cpp:1499-1506`).
  The colour is always applied as the object colour with full alpha (`:1508-1509`), so a white texture
  takes `color1` as a tint.
- `SPF_ALLOWSHADERS` passes -1 as the shader override so the texture's GLDEFS material shader runs;
  without it the override is 0, the default shader (`hw_sprites.cpp:1455`, `:238`). Shader rules are in
  `12_MODEL_LOOKS` §7.

**Light and fog.** Light level is the sector's sprite light (`hw_sprites.cpp:1451`), replaced by a 3D
floor's light when the particle is under one (`:1469-1486`). `SPF_FULLBRIGHT` forces 255 and clears the
colormap colour (`:1492-1497`). Sector colour and additive colour are applied (`hw_sprites.cpp:186-195`),
and fog is set from the sector (`:223`). If the level has dynamic lights and the particle is not
fullbright, the renderer walks the light list of the particle's section on the CPU for every particle,
every eye (`hw_sprites.cpp:177-185`; loop at `src/rendering/hwrenderer/scene/hw_spritelight.cpp:110-205`);
the switch is `gl_light_particles`, default true (`src/rendering/hwrenderer/hw_dynlightdata.cpp:46`), and
"has dynamic lights" is false while `gl_lights` is off (`src/d_main.cpp:411-415`).

**Interpolation.** Pool particles are extrapolated: drawn at `Pos + Vel * ticfrac`, roll at
`Roll + RollVel * ticfrac` (`hw_sprites.cpp:1579-1594`). The fraction is forced to 0 while paused or
frozen (`:1512-1514`). Alpha and size change in whole-tic steps only.

**Facing.** Particles tilt with view pitch when `gl_billboard_particles` is on (default true,
`hw_sprites.cpp:95`) and `SPF_NO_XY_BILLBOARD` is not set (`:411`). Yaw faces the centre-eye position
(fact 7).

**Sorting.** All particles go to the translucent list (fact 1). That list is sorted against translucent
walls and flats and then by depth (`src/rendering/hwrenderer/scene/hw_drawlist.cpp:641-707`,
`:595-603`), and drawn with depth writes off (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:603-605`).
The sort uses `std::stable_sort` on the sprite run (`hw_drawlist.cpp:610-634`), per eye.

### 3.4 The pool, the cap, and replacement

- The pool is a per-level array (`src/g_levellocals.h:670-675`). It is sized from `r_maxparticles`, or from
  the `-numparticles` command-line value, clamped to 100..65535 (`p_effect.cpp:171-187`).
- `r_maxparticles`: **cvar default 4000**; 0 is turned into 4000; above 65535 becomes 65535; below 100
  becomes 100 (`src/g_cvars.cpp:125-132`). **65535 is the hard limit.** Changing the cvar in a level
  rebuilds the pool and so deletes every live particle (`g_cvars.cpp:134-140`; `p_effect.cpp:185-186`).
- At a full pool `NewParticle` returns null unless the caller asked to replace (`p_effect.cpp:140-144`).
  `P_SpawnParticle` then does nothing (`p_effect.cpp:350-352`). No error is printed.
- With `SPF_REPLACE` the oldest live particle is freed and its slot reused (`p_effect.cpp:143`). "Oldest"
  is the tail of the active list (`g_levellocals.h:671`; maintained at `p_effect.cpp:127-131`, `:159-162`).
- The built-in effects never replace: they call `NewParticle(Level)` or `JitterParticle`, whose `replace`
  is false (`p_effect.cpp:389`, `:615`, `:771`). At a full pool a rail trail simply stops
  (`p_effect.cpp:774-775`, `:847-848`).
- `r_particles` off hides pool particles (they are not linked for drawing, `p_effect.cpp:233-236`) but
  they still think. It has no archive flag (`p_effect.cpp:65`).

### 3.5 What particles cannot do

- **Collide or bounce:** no test in `P_ThinkParticles` (`p_effect.cpp:284-345`). They pass through floors.
- **Be saved:** not serialized (fact 3); the pool is wiped at map setup (`src/p_setup.cpp:575`) and at
  level init (`src/g_level.cpp:1807-1808`). After a load the air is empty.
- **Be synced:** built-in effects use the unsynced `M_Random` (`p_effect.cpp:396`, `:455`), actor trails
  only run for actors that render locally (`src/playsim/dthinker.cpp:137`), and each machine has its own
  `r_maxparticles` (an archived local cvar, `g_cvars.cpp:125`). Spawning particles from play code is
  harmless in a netgame because nothing reads them back.
- **Be translated:** forced to no translation (`hw_sprites.cpp:1569`).
- **Have a non-square shape or a per-axis scale:** one `size` (`p_effect.h:91`).

### 3.6 Minimal examples

```
// ZScript. A burst of additive sparks from an actor. Lives 20 tics, falls, shrinks.
class RSSparkBurst : Actor
{
    States
    {
    Spawn:
        TNT1 A 0 NoDelay
        {
            TextureID tex = TexMan.CheckForTexture("RSSPARK", TexMan.Type_Any);
            for (int i = 0; i < 24; i++)
            {
                A_SpawnParticleEx("FFC040", tex, STYLE_Add, SPF_FULLBRIGHT | SPF_RELATIVE,
                    20, 6, frandom(0, 360), 0, 0, 8,
                    frandom(1, 4), 0, frandom(1, 5),
                    0, 0, -0.35,
                    1.0, -1, -0.2);
            }
        }
        Stop;
    }
}
```

```
// ZScript. The same from any play code with no actor: fill every field.
static void RSPuffAt(Vector3 where)
{
    FSpawnParticleParams p;
    p.color1 = "A0A0A0";
    p.texture = TexMan.CheckForTexture("RSSMOKE", TexMan.Type_Any);
    p.style = STYLE_Translucent;
    p.flags = SPF_ROLL | SPF_REPLACE;
    p.lifetime = 35;
    p.size = 20;
    p.sizestep = 0.5;
    p.pos = where;
    p.vel = (0, 0, 0.5);
    p.accel = (0, 0, 0);
    p.startalpha = 0.6;
    p.fadestep = -1;          // -1 = fade over the lifetime
    p.startroll = frandom(0, 360);
    p.rollvel = 2;
    p.rollacc = 0;
    Level.SpawnParticle(p);
}
```

**Gotchas.**

- `fadestepf` 0 means the particle stays at full alpha and pops out at the end of its life (§2.2).
- `A_SpawnParticle` clamps a positive fade step to 0..1 (`p_actionfunctions.cpp:1673`); the `Ex` form
  clamps to -1..1 (`:1733`).
- `SPF_REPLACE` on a big effect eats other effects' particles, oldest first. Use it for short, important
  bursts only.
- The ACS function passes its 16th argument where the fade step goes and its 15th where the size step
  goes (`p_acs.cpp:6568` against the signature at `p_effect.h:143`). Do not port ACS particle calls to
  ZScript argument by argument.
- The examples use `TexMan.CheckForTexture` and `TexMan.Type_Any`
  (`wadsrc/static/zscript/engine/base.zs:317`, `:276`); the texture API is in `14_ZSCRIPT_LANGUAGE` §14.5.

---

## 4. `VisualThinker`

### 4.1 What it is

A native `Thinker` subclass (`visualthinker.zs:1`; `p_visualthinker.h:31-74`) that carries one embedded
`particle_t` (`p_visualthinker.h:52`) and is drawn through the particle path as a full sprite
(`hw_sprites.cpp:1517-1520`, `:1635-1705`).

| | Pool particle | VisualThinker | Actor |
|---|---|---|---|
| Storage | fixed pool slot (`p_effect.cpp:137-164`) | garbage-collected thinker object (`p_effect.cpp:1056`) | thinker object |
| Cap | `r_maxparticles` (§3.4) | none in the engine | none in the engine |
| Per-tic code | native only (`p_effect.cpp:284-345`) | native `Tick` (`p_effect.cpp:1140-1187`) or your override | `AActor::Tick` (`src/playsim/p_mobj.cpp:3910`) plus states |
| Moves by | velocity and acceleration | velocity only; no acceleration, fade or lifetime in the native tick | full physics |
| Collides | no | no | yes |
| Saved | no | yes (`p_effect.cpp:1350-1383`) | yes |
| Sprite scale, offset, flip, translation | no | yes | yes |
| Flat or wall sprite | no | no (§4.5) | yes |
| Interpolation | extrapolated from velocity | between `Prev` and `Pos` (`p_effect.cpp:1204-1211`) | yes |
| Stat number | n/a | `STAT_VISUALTHINKER` (`p_visualthinker.h:38`; `src/playsim/statnums.h:72`) | `STAT_DEFAULT` |

`STAT_VISUALTHINKER` is the entry after `STAT_BOT` in the native enum that starts `STAT_DEFAULT = 100`
(`statnums.h:67-72`), so its value is 105. The script-side `EStatnums` enum stops at `STAT_BOT` and does
not name it (`doombase.zs:151-184`); pass 105 to a `ThinkerIterator` if you need to walk them.

### 4.2 Lifecycle

1. `VisualThinker.Spawn(...)` (`visualthinker.zs:39-62`) or `Level.SpawnVisualThinker(type)`
   (`doombase.zs:561`). The native refuses a null, non-VisualThinker or abstract class
   (`p_effect.cpp:1041-1054`), creates the thinker, sets defaults (`p_effect.cpp:993-1019`: scale 1,
   alpha 1, light level -1, style Normal, colour white, no translation) and links it at the head of the
   level's list (`p_effect.cpp:1012-1018`).
2. Your `BeginPlay` override runs (`p_effect.cpp:1059-1066`). `Spawn` then fills the fields from its
   arguments (`visualthinker.zs:47-59`), so anything `BeginPlay` wrote to those fields is overwritten.
3. Each tic the native `Tick` (`p_effect.cpp:1140-1187`): destroys the thinker if it has no valid texture
   and is not in particle mode (`:1145-1149`); if frozen, only refreshes the sector and returns
   (`:1151-1157`); otherwise stores `Prev` and `PrevRoll`, moves by `Vel` with portal handling, and
   updates the sector and sprite info (`:1158-1186`).
4. It lives until script calls `Destroy()`. **Nothing in the engine ends it.** `OnDestroy` unlinks it and
   zeroes alpha (`p_effect.cpp:1021-1032`).

### 4.3 Overriding `Tick`, and the gotchas

`Tick` is `virtual` on `Thinker` (`doombase.zs:189`), so a subclass may override it. The native comment
says to call `Super.Tick()` (`p_effect.cpp:1139`); the script comments say what to do if you do not
(`visualthinker.zs:36-37`): call `UpdateSector()` after moving `Pos`, and `UpdateSpriteInfo()` after
changing `Texture` when `SPF_LOCAL_ANIM` is used. If you skip `Super.Tick()` you must also write `Prev`
yourself, or interpolation will run from a stale point (`p_effect.cpp:1158`, `:1204-1211`).

- **Fading and lifetime are yours to write.** The native tick has neither (`p_effect.cpp:1140-1187`).
- **`SetRenderStyle`**: the VM entry point writes the value with no range check (`p_effect.cpp:1304-1311`);
  only the direct-call helper checks the range (`p_effect.cpp:1296-1302`). The Quest build has no JIT
  (`14_ZSCRIPT_LANGUAGE` §15.4), so it always goes through the unchecked entry point. Pass a real `ERenderStyle`
  (`wadsrc/static/zscript/engine/base.zs:52-74`).
- **Depth.** Every VisualThinker is drawn with the alpha test off in the translucent list, whatever its
  style (`hw_sprites.cpp:1703-1704`; fact 1). Style Normal still costs a sorted, blended draw.
- **Time freeze.** `IsFrozen()` is "level frozen and no `SPF_NOTIMEFREEZE`" (`p_effect.cpp:1280-1283`).
  A frozen VisualThinker is drawn with no interpolation (`hw_sprites.cpp:1642-1643`). An overridden
  `Tick` that never asks `IsFrozen()` keeps running in a freeze. `10_TIME` §3 uses this.
- **Pause.** No thinker runs while paused (`src/p_tick.cpp:96-114`).
- **Rolled sprites** are shrunk and re-proportioned for the map's pixel ratio unless `SPF_STRETCHPIXELS`
  is set (`hw_sprites.cpp:1676-1681`).
- **`SPF_ALLOWSHADERS`, `SPF_FULLBRIGHT`, `SPF_ROLL`, `SPF_ROLLCENTER`, `SPF_NO_XY_BILLBOARD`,
  `SPF_LOCAL_ANIM`, `SPF_NOTIMEFREEZE`** all apply to a VisualThinker through its `Flags` field, by the
  same renderer lines as §2.3. `SPF_REPLACE` and the `REL` flags mean nothing here.
- **Particle mode** (`SetParticleType`, `visualthinker.zs:66-83`): the thinker is drawn as a plain
  particle of size `Scale.X` in colour `scolor`, with no texture of its own (`hw_sprites.cpp:1533-1538`,
  `:1527-1532`). It then needs no texture to stay alive (`p_effect.cpp:1134-1137`).

### 4.4 Minimal example

```
// ZScript. A smoke puff that rises, grows, fades and removes itself.
class RSSmoke : VisualThinker
{
    int life;

    override void Tick()
    {
        Super.Tick();                 // moves by Vel, stores Prev, updates sector
        if (IsFrozen()) return;
        life++;
        Scale *= 1.03;
        Alpha -= 1.0 / 30;
        Roll += 3;
        if (life >= 30 || Alpha <= 0) Destroy();
    }

    static void Make(Vector3 where)
    {
        let tex = TexMan.CheckForTexture("RSSMOKE", TexMan.Type_Any);
        VisualThinker.Spawn("RSSmoke", tex, where, (0, 0, 0.6), 0.7,
            SPF_ROLL, frandom(0, 360), (0.5, 0.5), (0, 0), STYLE_Translucent);
    }
}
```

### 4.5 Limits

- **No flat or wall orientation.** The flat-sprite and wall-sprite branches of the vertex code test the
  actor's render flags (`hw_sprites.cpp:376`, `:427-430`), and a VisualThinker is drawn with no actor
  (`hw_sprites.cpp:1461`). A scorch mark on a floor must be a `+FLATSPRITE` actor (§6.6).
- **No sprite frames or rotations.** It draws one `TextureID` (`hw_sprites.cpp:1647-1650`). Animate by
  assigning `Texture`, or use an ANIMDEFS animation.
- **No dynamic light attachment, no sound, no collision, no states.** None of these exist on the class
  (`visualthinker.zs:1-89`).
- **Per-frame list walk.** Every frame the engine clears a sprite array on every subsector of the level
  and then walks all VisualThinkers (`p_effect.cpp:213-224`). The clear is paid even with none alive.
- **A console `summon` of a VisualThinker class name works** (`src/d_net.cpp:2465-2478`); handy for
  testing.

---

## 5. Built-in effects a mod can trigger and tune

### 5.1 Bullet puffs

`SpawnPuff` / `P_SpawnPuff` (`p_mobj.cpp:6314-6394`) spawns the puff actor with replacement on
(`:6322`), then:

- `+RANDOMIZE` shortens its first state by 0-3 tics (`p_mobj.cpp:6325-6330`).
- `+HITTARGET`, `+HITMASTER`, `+HITTRACER` point the puff's `target`, `master` or `tracer` at the victim
  (`p_mobj.cpp:6333-6338`); `+PUFFGETSOWNER` sets `target` to the shooter (`p_mobj.cpp:6340-6341`).
- State choice: `Death.Sky` when the shot hit sky (`p_mobj.cpp:6356-6359`), `Crash` when it did not hit a thing
  (`:6360-6363`), `Death.Extreme` when it hit a bleeding thing (`:6364-6367`), the `Melee` state at melee
  range (`:6368-6373`), else `Spawn`.
- `cl_pufftype` (cvar default 0, `p_mobj.cpp:166`): when non-zero and the puff has `+ALLOWPARTICLES`, 32
  grey particles are added, and at exactly 1 the puff sprite is made invisible but still exists
  (`p_mobj.cpp:6377-6381`). Stock `BulletPuff` has the flag
  (`wadsrc/static/zscript/actors/doom/doommisc.zs:56-62`).
- Sounds: `SeeSound` when a thing was hit, else `AttackSound` (`p_mobj.cpp:6383-6390`).

In `P_LineAttack` the decal for a wall hit is skipped by `LAF_NOIMPACTDECAL` or a puff with `+NODECAL`
(`p_map.cpp:4975`); a puff with `+FORCEDECAL` and its own `Decal` wins over the weapon's
(`p_map.cpp:4983-4986`). Flag definitions: `thingdef_data.cpp:183` (`ALWAYSPUFF`), `:203`
(`BLOODLESSIMPACT`), `:205` (`PUFFONACTORS`), `:209` (`RANDOMIZE`), `:227` (`ALLOWPARTICLES`), `:255`
(`PUFFGETSOWNER`), `:303-307` (`HITTARGET`, `HITMASTER`, `HITTRACER`, `NODECAL`, `FORCEDECAL`).

### 5.2 Blood

- `BloodType "Blood", "BloodSplatter", "AxeBlood"` is the default (`actor.zs:449`); the property takes one
  to three class names (`thingdef_properties.cpp:857-880`). `GetBloodType(type)` is virtual
  (`actor.zs:607`), so a class can pick blood in code.
- `BloodColor` sets the colour and builds a translation (`thingdef_properties.cpp:845-852`); the spawned
  blood actor gets that translation unless it has `+DONTTRANSLATE` (`p_mobj.cpp:6444-6447`).
- `SpawnBlood` (`p_mobj.cpp:6417-6506`): spawns the blood actor with upward speed 2 (`:6431-6432`); in
  Doom, Strife and Chex it advances the spawn state for low damage (`:6450-6496`).
- `BloodSplatter` (`p_mobj.cpp:6526-6557`) and the axe variant (`:6565-6598`) spawn the second and third
  blood classes.
- **`cl_bloodtype`** (cvar default 0, `p_mobj.cpp:167`): 0 sprites only; 1 sprites and 40 particles; 2
  particles only, with the blood actor **still spawned** and made invisible (`p_mobj.cpp:6424-6427`,
  `:6499-6503`). It is forced to 0 for a blood class without `+ALLOWPARTICLES` (`:6426-6427`).
- **Wall blood decals** come from `TraceBleed` (`p_map.cpp:5357-5436`): one to three 172-unit traces,
  the number set by damage (`:5375-5405`), each sticking the decal `BloodSplat` on a wall it reaches,
  tinted with half the blood colour (`:5416-5432`). High damage has a small chance of one `BloodSmear`
  instead (`:5394-5399`). Nothing is sprayed for `+NOBLOOD`, `+NOBLOODDECALS`, invulnerable or dormant
  victims (`:5367-5373`). Gate: `cl_bloodsplats`, cvar default true (`p_map.cpp:102`, `:5359`). They count
  against `cl_maxdecals` (§6.3).

### 5.3 Rocket and grenade trails

Two separate mechanisms hang off the same flags:

| Part | Gate | Code |
|---|---|---|
| Particle trail: 7 particles per tic behind a `+ROCKETTRAIL` actor | `cl_rockettrails & 1` | `p_effect.cpp:445-494` |
| Particle trail: 6 smoke particles per tic behind a `+GRENADETRAIL` actor | `cl_rockettrails & 1` | `p_effect.cpp:495-502` |
| Sprite trail: a `RocketSmokeTrail` actor every 4 tics | spawned always; **visible** only with `cl_rockettrails & 2` | `p_mobj.cpp:4041-4055` |
| Sprite trail: a `GrenadeSmokeTrail` actor every 8 tics | same | `p_mobj.cpp:4056-4073` |

`cl_rockettrails` is **2 by default in this fork**, with the comment that sprite trails are the VR default
(`p_effect.cpp:61`). So on a stock Quest install a `+ROCKETTRAIL` missile shows smoke sprites and no
particles. The trail actors are spawned with replacement on (`p_mobj.cpp:4047`, `:4065`), so a mod can
replace `RocketSmokeTrail` (`wadsrc/static/zscript/actors/shared/splashes.zs:237-256`) with its own class.

The particle part runs from the end-of-tic actor pass, only for actors that render locally and only when
the level is not frozen (`src/playsim/dthinker.cpp:137-140`).

`fountaincolor` (1-7; `wadsrc/static/zscript/actors/shared/fountain.zs:3-12`) on any actor emits one
particle every second tic from the top of the actor (`p_effect.cpp:503-520`, `:408-436`). It is a plain
writable field (`actor.zs:248`), so any actor can become a fountain: `fountaincolor = 1;`.

`+VISIBILITYPULSE` (`thingdef_data.cpp:361`) pulses alpha by 1/32 per tic (`p_mobj.cpp:4097-4110`).
`FX_RESPAWNINVUL` draws three particles a tic around a respawn-protected player (`p_effect.cpp:521-547`);
its flag is in the engine's internal flag table, not the public one (`thingdef_data.cpp:111`, table
`:84-112`).

### 5.4 Railgun trails

`A_RailAttack` (weapon, `stateprovider.zs:420-465`) and `A_CustomRailgun` (monster, `actor.zs:1213`) both
end in `P_RailAttack`, which calls `P_DrawRailTrail` last (`p_map.cpp:5854`).

Parameters that shape the trail (names from `stateprovider.zs:420`; struct `doombase.zs:941-959`):

| Parameter | Effect | Code |
|---|---|---|
| `color1` | outer spiral colour; a zero colour gives the default blue mix; the spiral is skipped for -1, when a `spawnclass` is given, or by the player's rail cvars | `p_effect.cpp:759`, `:766`, `:794-806` |
| `color2` | inner core colour; zero gives the default greys | `p_effect.cpp:830`, `:835`, `:874-884` |
| `maxdiff` | random walk of the core (or of spawned actors) per step, clamped to this | `p_effect.cpp:850-859`, `:922-931` |
| `duration` | particle life in tics; 0 means 35 for the spiral and 33 for the core | `p_effect.cpp:777`, `:844` |
| `sparsity` | multiplies the step between particles (step is `3 * cvar * sparsity` units) | `p_effect.cpp:761-762`, `:832-833` |
| `driftspeed` | scales the outward drift | `p_effect.cpp:789`, `:845` |
| `spiraloffset` | start angle of the spiral, default 270 | `p_effect.cpp:768` |
| `spawnclass` | if set, **no particles**: one actor every `sparsity` units (32 if below 1), given the shooter as `target` and the beam's angle and pitch | `p_effect.cpp:907-956` |
| `RGF_SILENT` | no rail sound | `p_effect.cpp:716` |
| `RGF_FULLBRIGHT` | particles get `SPF_FULLBRIGHT` | `p_effect.cpp:712`, `:783-786`, `:869-872` |
| `RGF_NOPIERCING` | stop at the first actor | `p_map.cpp:5711` |
| `RGF_CENTERZ` | do not add the attack height (non-VR origin only) | `p_map.cpp:5638-5641` |
| `RGF_NORANDOMPUFFZ` | puff without random Z | `p_map.cpp:5644-5647` |
| `RGF_EXPLICITANGLE` | spreads are exact offsets, not random | `stateprovider.zs:440-444` |
| `RGF_ISOFFHAND` | fire from the offhand; set automatically for an offhand weapon | `stateprovider.zs:428-432`; `p_map.cpp:5653-5659` |

Flag values: `constants.zs:246-252`.

**Particle count.** The trail has `length / 3` steps (`p_effect.cpp:711`). With the three cvars at their
defaults (`r_rail_smartspiral` false, `r_rail_spiralsparsity` 1, `r_rail_trailsparsity` 1;
`p_effect.cpp:62-64`) and `sparsity` 1, a rail draws one spiral particle and one core particle per 3
units. A 2048-unit shot is about 1365 particles; a 6000-unit shot is the whole default pool. When the pool
runs out the function returns and the rest of the beam is missing (`p_effect.cpp:774-775`, `:847-848`).
Raise `sparsity` for long ranges, or use `spawnclass`.

**What the VR build does with the origin.** When the shooter is a player whose `OverrideAttackPosDir` is
set, the trace starts at `AttackPos` (or `OffhandPos` with `RGF_ISOFFHAND`) and runs along the hand's
direction (`p_map.cpp:5649-5666`). `spawnofs_xy` and `spawnofs_z` are then applied along the hand's side
and up axes, **or zeroed** when `use_action_spawn_yzoffset` is off (`p_map.cpp:5668-5681`). Otherwise the
classic origin is used (`p_map.cpp:5683-5688`). The trail is drawn from the same start point, so in VR the
beam leaves the controller. A player rail also buzzes the firing hand when `damage` is above 0
(`p_map.cpp:5690-5705`). In a netgame the hand fields of other players are a separate question: see
`22_NETPLAY_SYNC` §7.

The rail sound is played at the camera when the camera is within 20 units of the trail start, else at the
nearest point of the trail (`p_effect.cpp:736-748`).

### 5.5 Sparks and `DrawSplash`

`DrawSplash(count, angle, kind)` (`actor.zs:877`) makes `count` orange spark particles that live 10 tics
and fall (`p_effect.cpp:564-581`). **Only `kind` 1 does anything**; every other value returns at once
(`p_effect.cpp:554-562`). The stock `Spark` map thing calls it on activation with `args[0]` or 32
particles (`wadsrc/static/zscript/actors/shared/spark.zs:12-17`).

`P_DrawSplash2` (grey, blood-coloured or smoke bursts, `p_effect.cpp:584-641`) has no script entry of its
own; it is reached through puffs, blood and the grenade trail (§5.1-§5.3).

### 5.6 Explosions, fog, debris, gibs, shatter, ice

All of these spawn actors. None uses the particle pool.

| Effect | What it does | Code |
|---|---|---|
| `A_Explode` | damage, optional nail hitscans, then a terrain splash check unless `XF_NOSPLASH`. **It draws nothing itself**; the explosion look is the actor's own sprite frames | `attacks.zs:702-751`; splash at `:679-694` |
| Teleport fog | spawns `TeleFogSourceType` / `TeleFogDestType` (default `TeleportFog`) with replacement on; a null class means no fog | `p_teleport.cpp:54-70`; defaults `actor.zs:442-443`; change with `A_SetTeleFog` (`actor.zs:1303`) |
| Monster respawn fog | the same teleport fog, old and new spot | `p_mobj.cpp:3143-3146`; `A_Respawn` with `RSF_FOG`, `p_actionfunctions.cpp:2124-2127` |
| Item respawn fog | spawns class `ItemFog` with replacement on | `inventory.zs:261-266` |
| `PickupFlash` | an actor class spawned at the item when picked up | `inventory.zs:871-873` |
| `A_SpawnDebris` | spawns `health` copies of the class (the class's `Health` is the count), each on a different owned state, thrown outward | `p_actionfunctions.cpp:1621-1641` |
| `A_TossGib` | one `Meat` (or `Junk` for `+NOBLOOD`) with random velocity | `strifefunctions.zs:57-72` |
| `A_Burst(chunktype)` | at least 24 chunks, more for big actors (`radius * height / 32`), copying the style and alpha; then the actor is destroyed | `p_actionfunctions.cpp:2022-2049` |
| `A_FreezeDeath` | makes the corpse solid, opaque, for 75-585 tics; plays `misc/freeze` | `ice.zs:84-113` |
| `A_GenericFreezeDeath` | the same after applying the `Ice` translation | `ice.zs:189-193` |
| `A_FreezeDeathChunks` | at least 24 `IceChunk` actors, same size rule; a dead player's view rides `IceChunkHead` | `ice.zs:136-152`, `:153-177` |

Budget note: one `A_Burst` or `A_FreezeDeathChunks` is 25 or more actors at once, each a full `AActor`
with physics. Three in one tic is a visible spike on a Quest (from the code, not measured).

### 5.7 Lightning

- `Level.ForceLightning(mode, tempSound)` (`doombase.zs:538`): creates the lightning thinker if the level
  has none and makes it flash now (`a_lightning.cpp:301-312`, `:223-240`). Mode 0 flashes and lets random
  lightning continue; mode 1 flashes once and stops; mode 2 stops (`a_lightning.cpp:225-239`). Also line
  special 109 `Light_ForceLightning` (`src/playsim/p_lnspec.cpp:2088-2091`, `:3701`), reachable through
  `Level.ExecuteSpecial` (`20_MAPS_LEVELS` §4.2).
- A flash lasts 8-15 tics at a light level of 200-231 (`a_lightning.cpp:148-149`). It is applied to
  sectors with a sky ceiling or one of the three lightning sector specials (`a_lightning.cpp:155-172`).
  It is a sector light change, so it adds no draw cost.
- MAPINFO `lightning` turns the random thinker on for a map (`src/gamedata/g_mapinfo.cpp:1789`).
- The Hexen lightning *weapon* actors (`Lightning`, `LightningZap`, in
  `wadsrc/static/zscript/actors/hexen/magelightning.zs:108`, `:372`) are ordinary sprite actors in a
  column. They are a pattern to copy, not a primitive.

### 5.8 Tracers and flame trails

- `A_FireBullets` and `A_CustomBulletAttack` take a `missile` class: a real projectile is spawned and
  aimed along the hitscan (`stateprovider.zs:156-177`; `attacks.zs:47`). That is the stock tracer.
- `A_Fire` / `A_FireCrackle` (`wadsrc/static/zscript/actors/doom/archvile.zs:166`, `:177`) move a flame
  actor in front of a target; `A_Tracer` (`wadsrc/static/zscript/actors/doom/revenant.zs:223`) is the
  homing-with-smoke routine. Both are ZScript, so read and copy them.
- No "flame trail" native exists. Search: `grep -rniE "native.*(beam|ribbon|trail)" wadsrc/static/zscript`
  gives 0 hits.

---

## 6. Decals

### 6.1 Minimal DECALDEF

```
// DECALDEF
fader RSScorchFade { DecayStart 20.0  DecayTime 8.0 }

decal RSScorchLower 1201
{
    pic RSSCORL
    shade "00 00 00"
    x-scale 0.6
    y-scale 0.6
    randomflipx
    randomflipy
}

decal RSScorch 1200
{
    pic RSSCORA
    add 0.8
    fullbright
    animator RSScorchFade
    lowerdecal RSScorchLower
    randomflipx
}

decalgroup RSScorches { RSScorch 3  RSScorchLower 1 }
generator RSPlasmaBall RSScorches
```

Every DECALDEF lump is read (`decallib.cpp:275-279`), and then each actor class's `Decal "Name"` property
is resolved to a template (`decallib.cpp:281-296`). A `generator` line and a `Decal` property do the same thing
(`decallib.cpp:563-566`; `thingdef_properties.cpp:975-979`).

### 6.2 `A_SprayDecal`

`A_SprayDecal(String name, double dist = 172, vector3 offset = (0,0,0), vector3 direction = (0,0,0),
bool useBloodColor = false, color decalColor = 0, TranslationID translation = 0)` (`actor.zs:1315`).

| Argument | Behaviour | Code |
|---|---|---|
| `name` | DECALDEF decal or group name | `a_decals.cpp:704-709` |
| `dist` | trace length | `a_decals.cpp:853` |
| `offset` | zero: start at the actor's mid height; else actor position plus this (absolute axes) | `a_decals.cpp:832-836` |
| `direction` | zero: the actor's yaw and pitch; else this vector as given | `a_decals.cpp:839-848` |
| `useBloodColor` | use the caller's `BloodColor` and blood translation | `a_decals.cpp:850-851` |
| `decalColor` | shade colour override (non-zero) | `a_decals.cpp:851`, `:752-755` |
| `translation` | used only for a `translatable`, unshaded decal | `a_decals.cpp:757-762` |

It only makes a decal when the trace ends on a wall (`a_decals.cpp:853-859`). It has no flags argument.

### 6.3 The limit and eviction

- `cl_maxdecals`: **cvar default 20** (`src/g_cvars.cpp:102`). 0 turns automatic decals off entirely
  (`a_decals.cpp:702`, `:723`). Lowering it deletes the oldest at once (`g_cvars.cpp:108-118`).
- Each new automatic decal raises the level's count, and when the count reaches the cvar the first
  thinker in the `STAT_AUTODECAL` list (the oldest) is destroyed (`a_decals.cpp:668-681`). The test is
  "reaches", so the number alive after any spawn is at most `cl_maxdecals - 1`: **19 by default**.
- Things that each take a slot: every decal a spread makes on a neighbouring wall (`a_decals.cpp:788-793`),
  every `lowerdecal` (`a_decals.cpp:725-736`), every blood splat (§5.2).
- A decal whose `fader` finishes frees its slot (`src/playsim/mapthinkers/a_decalfx.cpp:80-82`;
  `a_decals.cpp:689-692`).
- There is no hard upper limit in the code other than the integer cvar.

With the default of 20, one shotgun blast against a wall replaces most of the decals on the map. A mod
cannot count on its decals lasting. A player can raise the cvar; a mod can ask in its options menu
(`24_CVARS` §6 for what script may write).

### 6.4 Which surfaces take a decal

`StickToWall` (`a_decals.cpp:252-341`) decides:

| Surface | Result | Code |
|---|---|---|
| One-sided wall | yes (middle texture) | `a_decals.cpp:281-289` |
| Lower texture of a two-sided line (hit point below the back floor) | yes | `a_decals.cpp:290-298` |
| Upper texture (hit point above the back ceiling) | yes | `a_decals.cpp:299-307` |
| Side of a 3D floor, when the trace reported which one | yes | `a_decals.cpp:308-329` |
| Anything else on a two-sided line: the open gap and its **middle texture** | **no** | `a_decals.cpp:330` |
| A texture flagged no-decals | no | `a_decals.cpp:333-338` |
| A wall with `WALLF_NOAUTODECALS` (UDMF `nodecals`) | no automatic decals | `a_decals.cpp:723`, `:783`; `src/maploader/udmf.cpp:1414` |
| A line that is a visual portal, or a horizon line | no (hitscan path) | `p_map.cpp:4975` |

Animated and warped textures are no-decal unless their ANIMDEFS entry says otherwise
(`src/gamedata/textures/animations.cpp:411-420`, `:686-691`), and TEXTURES has a `NoDecals` keyword
(`src/common/textures/multipatchtexturebuilder.cpp:670-672`).

The renderer adds one more rule: decals are drawn only on solid wall parts and on 3D-floor sides whose
texture is not masked (`src/rendering/hwrenderer/scene/hw_walls.cpp:580-597`;
`hw_decal.cpp:211`), plus mirror surfaces (`src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:84-89`).

**Spreading.** A decal wider than its wall is cloned onto the neighbouring walls
(`a_decals.cpp:602-633`), unless `cl_spreaddecals` is off (cvar default true, `g_cvars.cpp:48`;
`a_decals.cpp:764-770`).

**Polyobjects:** neither `a_decals.cpp` nor `hw_decal.cpp` has a polyobject branch
(`grep -n -i "poly"` in both gives only a comment about clipping to a polygon, `hw_decal.cpp:277`). See
"Not settled".

### 6.5 Permanent decals from script: HACK, cost S

The map `Decal` actor calls its native `SpawnDecal` in `BeginPlay` and destroys itself
(`decal.zs:5-10`). The native reads the decal number from `args[0] + (args[1] << 8)`
(`a_decals.cpp:903-904`), or, when `args[0]` is negative, takes its absolute value as a name index and
looks the decal up by name (`a_decals.cpp:896-900`); it looks for a wall within 64 units **behind** the actor
(`a_decals.cpp:916-919`), and creates the decal with `permanent` true (`a_decals.cpp:919`, `:868-884`).
A permanent decal is a plain `DBaseDecal` in `STAT_DECAL`, skips the `cl_maxdecals` test, skips the
`CheckMax` count, and ignores `WALLF_NOAUTODECALS` (`a_decals.cpp:723`, `:737-738`, `:749`;
`a_sharedglobal.h:22`).

`args` must be set before `BeginPlay` runs, so use a subclass:

```
// ZScript. Sticks DECALDEF decal number 1200 on the wall behind this spot, for good.
class RSPermScorch : Decal
{
    override void BeginPlay()
    {
        args[0] = 1200;      // decal id from DECALDEF; args[1] stays 0
        Super.BeginPlay();   // SpawnDecal(), then Destroy()
    }
}
// usage, facing away from the wall:
//   let d = Actor.Spawn("RSPermScorch", hitpos - walldir * 4);   // then nothing else: it is gone
```

A decal with no id can be given by name: `args[0] = -int(Name("RSScorch"));` (a name converts to int
only with an explicit cast, `src/common/scripting/backend/codegen.cpp:1043`). By code reading, not run.

The actor's angle at `BeginPlay` is whatever `Spawn` gave it (0), so the wall must lie toward angle 180
from the spawn point, or the subclass must set `Angle` before calling `Super.BeginPlay()`.

**Costs of the hack.** Nothing ever removes these decals, so the mod must ration them. `Actor.Spawn`
gives no handle to the decal. A `fader` animator still removes a permanent decal when it ends
(`a_decalfx.cpp:80-82`), which is the clean way to give them a lifetime. This is by code reading; confirm
on device.

### 6.6 No floor or ceiling decals: WALL, and the flat-sprite substitute

A decal stores a `side_t *` (`a_sharedglobal.h:53`), is linked into that side's list
(`a_decals.cpp:254-263`), and every spawn route tests for a wall hit (`a_decals.cpp:855`, `:879`;
`p_map.cpp:4975`, `:5418`). There is no flat equivalent.

Substitute: a `+FLATSPRITE` actor (flag at `thingdef_data.cpp:368`). The renderer lays its quad in the
plane given by the actor's angle, pitch and roll (`hw_sprites.cpp:376-407`) and gives it a depth bias so
it does not z-fight the floor (`hw_sprites.cpp:292-295`, where `polyoffset` is the return value set at
`:407` and `:594`).

```
// ZScript. A scorch mark on the floor.
class RSFloorScorch : Actor
{
    Default
    {
        +FLATSPRITE +NOBLOCKMAP +NOGRAVITY
        RenderStyle "Translucent";
        Alpha 0.8;
    }
    States
    {
    Spawn:
        RSSC A 700;
        RSSC A 1 A_FadeOut(0.02);
        Wait;
    }
}
```

(`NOBLOCKMAP` and `NOGRAVITY`: `thingdef_data.cpp:122`, `:127`; `A_FadeOut`: `actor.zs:1222`.) A flat
sprite does not follow a slope by itself; set `Pitch` and `Roll` from the floor plane. It is an
actor: it ticks, it is saved, it is one translucent draw per eye, and nothing caps it, so give it a
lifetime.

### 6.7 Saves, netplay, render cost

- **Saves.** Decals are thinkers and serialize their fields (`a_decals.cpp:175-192`); each side saves its
  list head (`src/p_saveg.cpp:171`); the automatic count is rebuilt on load (`p_saveg.cpp:1057-1059`).
- **Netplay.** Decals are created by play code on every machine, but the cap is a local archived cvar
  (`g_cvars.cpp:102`), `cl_spreaddecals`, `cl_bloodsplats` and `cl_missiledecals` are local too
  (`g_cvars.cpp:48`; `p_map.cpp:102`; `p_mobj.cpp:164`), and the source itself notes that machines can
  disagree about decals (`decallib.cpp:60-61`). Treat decals as local looks. Never branch gameplay on
  whether a decal exists. Random flips use a named RNG, `pr_decal` (`decallib.cpp:64`, `:992`); rules for
  that are in `22_NETPLAY_SYNC` §5.
- **Render cost.** Each visible decal is its own four-vertex draw (`hw_decal.cpp:99`, or one per 3D-floor
  light slice, `:105-126`), with its own material bind (`hw_decal.cpp:79`), in a pass with depth writes
  off and a depth bias (`hw_decal.cpp:141-169`), once per eye. Decals are only processed for walls that
  are drawn (`hw_walls.cpp:585-597`). Animators are one more thinker per animated decal while they run
  (`a_decalfx.cpp:66`, `:112`, `:167`, `:209`).
- **Decals on models:** WALL, see `12_MODEL_LOOKS` §14.

---

## 7. Screen effects, and what the headset shows

How the Quest build draws a frame, for this section: `vr_mode` is forced to 15 when the engine is built
with `USE_OPENXR` (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:56-61`; the define is set at
`mobile/Android_src.mk:15`), which selects the OpenXR device mode (`hw_vrmodes.cpp:264-267`). That mode
reports `IsVR()` true (`src/common/rendering/hwrenderer/data/hw_openxrdevice.h:74`). At the end of a
frame, for each eye, the renderer first draws the 2D commands flagged "outside 2D" with a full-eye
projection, then the rest of the 2D on the HUD quad (`src/common/rendering/gl/gl_postprocess.cpp:130-145`;
filter at `src/common/rendering/hwrenderer/hw_draw2d.cpp:125-132`; full-eye projection at
`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:342-361`). The GLES backend does the same
(`src/common/rendering/gles/gles_postprocess.cpp:126-141`).

### 7.1 `A_Quake` and `A_QuakeEx`

`A_Quake(intensity, duration, damrad, tremrad, sfx)` (`actor.zs:1283`) is `A_QuakeEx` with X and Y set to
`intensity`, Z 0, no flags, damage multiplier 1 and thrust multiplier 0.5
(`src/playsim/mapthinkers/a_quake.cpp:466-469`).

`A_QuakeEx` parameters (`actor.zs:1284`; native `p_actionfunctions.cpp:3402-3426`):

| Parameter | Meaning | Code |
|---|---|---|
| `intensityX/Y/Z` | shake per axis; each **clamped to 0..9** | `a_quake.cpp:439-441` |
| `duration` | tics | `a_quake.cpp:64-65`, `:162` |
| `damrad` | radius in which grounded victims take damage and thrust; 0 disables both | `a_quake.cpp:130`, `:191` |
| `tremrad` | radius in which the view shakes | `a_quake.cpp:361` |
| `sfx` | looped on the quake spot's body channel, stopped at the end | `a_quake.cpp:125-128`, `:164-167` |
| `flags` | `QF_` below | |
| `mulWaveX/Y/Z` | waves per second per axis, with `QF_WAVE` | `a_quake.cpp:226-230`, `:395-397` |
| `falloff` | inner radius of full strength; strength falls linearly from there to the radius | `a_quake.cpp:312-328` |
| `highpoint` | tic at which a scaled quake peaks | `a_quake.cpp:249-250`, `:288-294` |
| `rollIntensity`, `rollWave` | camera roll shake | `a_quake.cpp:365`, `:374`, `:392` |
| `damageMultiplier` | scales damage | `a_quake.cpp:196-199` |
| `thrustMultiplier` | scales the random shove; **default 0.5** | `a_quake.cpp:206-211` |
| `damage` | exact damage per hit when 1 or more, else a random roll (`HitDice(1)`) | `a_quake.cpp:195-199` |

`QF_` flags (`constants.zs:666-679`):

| Flag | Effect | Code |
|---|---|---|
| `QF_RELATIVE` | shake along the view's own axes | `a_quake.cpp:377-382`, `:410-413` |
| `QF_SCALEDOWN` | strength falls over the duration | `a_quake.cpp:281-284` |
| `QF_SCALEUP` | strength rises over the duration | `a_quake.cpp:285-295` |
| `QF_MAX` | with both scale flags: invert the up-then-down envelope | `a_quake.cpp:258`, `:262`, `:269` |
| `QF_FULLINTENSITY` | with both scale flags: double the envelope | `a_quake.cpp:274-277` |
| `QF_WAVE` | sine wave instead of random noise; waves from several quakes add | `a_quake.cpp:372`, `:390-417` |
| `QF_3D` | distance test in 3D | `a_quake.cpp:358-359` |
| `QF_GROUNDONLY` | no shake for a viewer off the floor | `a_quake.cpp:354` |
| `QF_AFFECTACTORS` | damage and thrust hit all actors in range, not only players | `a_quake.cpp:132-146` |
| `QF_SHAKEONLY` | no damage (thrust still applies) | `a_quake.cpp:193` |
| `QF_DAMAGEFALLOFF` | damage and thrust fall off with distance | `a_quake.cpp:144`, `:189` |

**In VR.** The view offsets and roll are multiplied by `r_quakeintensity`
(`src/rendering/r_utility.cpp:1066-1082`), a float clamped to 0..1 whose **cvar default is 0**, with the
source comment "Defaulted to 0 for VR" (`r_utility.cpp:116-120`). So on a stock install a quake moves the
camera by nothing. What still happens: the sound, the damage and thrust inside `damrad`, and controller
vibration scaled by `vr_quake_haptic_level` (cvar default 0.8,
`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:127`; `r_utility.cpp:1085-1091`). On the Quest that
call reaches the controllers: `OpenXRDeviceMode::Vibrate` calls `QzDoom_Vibrate`
(`hw_openxrdevice.cpp:755-757`), which calls `TBXR_Vibrate`
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:392-394`), which stores the pulse per hand
(`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:508-525`) for the frame loop to send with
`xrApplyHapticFeedback` (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:527-548`). The vibration is computed only from the world-axis X
(left hand) and Y (right hand) shake (`r_utility.cpp:1086-1087`). A `QF_RELATIVE` quake fills the
relative fields instead (`a_quake.cpp:377-382`, `:410-413`), and Z and roll are never read, so those
quakes do not vibrate. Like the shake, it needs the camera inside `tremrad`. The haptics recipe is in
`99_OVERLOOKED` §1a. Nothing shakes while paused (`r_utility.cpp:1061`), and a no-clip player is skipped
(`a_quake.cpp:343-346`).

**Save bug to know.** `DEarthquake::Serialize` ends its chain with a semicolon after `rollwave`, so the
three lines after it are bare expressions and `damagemultiplier`, `thrustmultiplier` and `damage` are
**not saved** (`a_quake.cpp:100-103`). A quake that is running across a save and load comes back with
those three at zero: the loader builds each object from zero-filled memory or the class defaults
(`src/common/engine/serializer.cpp:703`; `src/common/objects/dobjtype.cpp:424-433`) and the class gives
the three fields no initial value (`src/playsim/a_sharedglobal.h:158-159`). By code reading, a loaded
quake therefore stops thrusting (`a_quake.cpp:206`) and does 1 damage per hit, the floor the damage code
applies (`a_quake.cpp:195-201`). Keep damaging quakes short.

### 7.2 Blends: `A_SetBlend`, pain, pickup, powerup, underwater

All of these end in `V_DrawBlend` (`src/rendering/2d/v_blend.cpp:385-397`), which the eye loop calls once
per eye (`src/rendering/hwrenderer/hw_entrypoint.cpp:200-201`). It queues one or two `Dim` quads. In VR
every `Dim` is flagged "outside 2D" (`src/common/2d/v_draw.cpp:1740-1742`), so the blend is drawn across
the whole eye image, not on the HUD quad.

| Source | Feeds | Scaled by (cvar default) | Visible on a stock Quest install? |
|---|---|---|---|
| `A_SetBlend(color1, alpha, tics, color2, alpha2)` (`actor.zs:1229`): a fade from one colour/alpha to another on the calling **player** | `player.BlendR/G/B/A` through a thinker (`p_actionfunctions.cpp:1940-1960`; `src/playsim/a_flashfader.cpp:99-133`), added at `v_blend.cpp:366-371` | nothing | **yes** |
| ACS `FadeTo` / `FadeRange` (`DoFadeTo`, `src/playsim/p_acs.cpp:3840-3842`) | the same four fields (`p_acs.cpp:3886-3889`) | nothing | yes |
| Pain flash: `damagecount` (set from damage, `src/playsim/p_interaction.cpp:1432`) coloured by `Player.DamageScreenColor` / `DamageFade` (`thingdef_properties.cpp:1717-1743`; `wadsrc/static/zscript/actors/player/player.zs:48`, `:2796-2799`) | `v_blend.cpp:151-173` | `blood_fade_scalar` (**0**, `v_blend.cpp:59`) | **no** |
| Pickup flash: `bonuscount` (`inventory.zs:887`) in GAMEINFO `pickupcolor` (`src/gamedata/gi.cpp:408`) | `v_blend.cpp:131-149` | `pickup_fade_scalar` (**0**, `v_blend.cpp:60`) | **no** (the pickup still buzzes both hands, `v_blend.cpp:135-142`) |
| Powerup tint: `Powerup.Color`, `Inventory.GetBlend()` (`inventory.zs:1186`; `wadsrc/static/zscript/actors/inventory/powerups.zs:264-268`) | `v_blend.cpp:111-130` | `powerup_fade_scalar` (**0**, `v_blend.cpp:61`) | **no** |
| Sector, 3D-floor and underwater tints | `v_blend.cpp:260-326` | translucent ones by `underwater_fade_scalar` (**0**, `v_blend.cpp:58`); opaque (alpha 255) ones become a multiply and are not scaled (`v_blend.cpp:303-318`) | translucent: no; multiply: yes |
| Poison, hazard and ice tints | `v_blend.cpp:182-228` | nothing | yes |

"Thing_Damage flashes" are just the pain flash row: any damage to the player raises `damagecount`.

`A_SetBlend` details: a pure white colour argument is turned into "no colour" (`p_actionfunctions.cpp:1949-1952`);
`tics` is the fade time (`:1958`); the thinker removes itself if its owner is not a player
(`a_flashfader.cpp:101-105`); it is saved (`a_flashfader.cpp:84-91`). Calling it from a non-player actor
does nothing visible.

**Design consequence.** A mod that relies on the red pain flash or a powerup tint gets nothing on a stock
Quest. If the cue matters, drive it yourself with `A_SetBlend` (play side, one player) or with §7.3.
Players turned these off for comfort; keep flashes short and dim.

### 7.3 A full-eye tint from ui code: BUILDABLE, cost S

`Screen.Dim(color, amount, x, y, w, h, style)` (`wadsrc/static/zscript/engine/base.zs:558`; native
`src/common/2d/v_draw.cpp:1773-1786`) goes through the same `DoDim`, so in VR it is also drawn full-eye
(`v_draw.cpp:1740-1742`). Called from an event handler's `RenderOverlay` (hook at
`src/g_statusbar/shared_sbar.cpp:1234`; see `15_EVENTS` §5) with the screen's own width and height, it
tints the whole view from ui code, per frame, with no playsim state.

```
// ZScript (ui). A soft vignette-free tint driven by a play-side value.
class RSTintHandler : EventHandler
{
    double tintAmount;    // written by play code, read here

    override void RenderOverlay(RenderEvent e)
    {
        if (tintAmount > 0)
            Screen.Dim("40 00 00", tintAmount, 0, 0, Screen.GetWidth(), Screen.GetHeight());
    }
}
```

`RenderOverlay` is declared at `wadsrc/static/zscript/events.zs:181`; `Screen.GetWidth` and `GetHeight`
at `base.zs:554-555`. `Dim` must be called inside a draw hook: outside one the native aborts the VM
(`v_draw.cpp:1783`). Only
`Dim` gets the full-eye treatment, and that applies to every `Dim`, including small ones a HUD draws as
a text backdrop: the rectangle is mapped onto the eye image, not the HUD quad, and all full-eye quads are
drawn before anything on the HUD quad whatever the call order (`gl_postprocess.cpp:133-143`). Textures
and text drawn with other `Screen` calls stay on the HUD quad
(`hw_draw2d.cpp:125-132` tests a flag that only `AddColorOnlyQuad` sets, `src/common/2d/v_2ddrawer.cpp:1006-1009`).
For anything shaped (vignette, scanlines), use a post-process shader with target `scene`
(`12_MODEL_LOOKS` §12).

### 7.4 `A_ZoomFactor` and `A_SetCrosshair`: WALL in the headset

- `A_ZoomFactor` writes the weapon's `FOVScale` and, with flag 1, the player's FOV at once
  (`weapons.zs:493-512`). The OpenXR eye ignores the engine's FOV: its projection comes straight from the
  runtime, with the generic call commented out (`hw_openxrdevice.cpp:229-237`; wrapper side
  `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:315-342`, where the Meta branch is
  `:324-338`). The renderer's own field-of-view value is also pinned in this build: the setter is compiled
  out and the getter returns the headset's value (`src/rendering/r_utility.cpp:185-198`), so culling does
  not narrow either. So the picture does not zoom.
  `FOVScale` still scales look input (`src/g_game.cpp:928-932`). A scope has to be built another way (a
  camera texture on a model, `12_MODEL_LOOKS` §11).
- `A_SetCrosshair` writes the weapon's `Crosshair` number (`weapons.zs:520-529`). The crosshair drawer
  returns at once in VR (`src/g_statusbar/shared_sbar.cpp:997-1002`). The stock Quest install loads a
  laser-sight mod instead (`QuestZDoom:assets/commandline.txt:1`).

### 7.5 Powerup colour maps

`Powerup.Colormap` (`thingdef_properties.cpp:1373`) makes a special colormap; the powerup reads its
colormap number out of the blend colour (`powerups.zs:199`) and writes it to the player's `fixedcolormap`
(`powerups.zs:221`). The renderer turns that into a fullbright scene
plus a colormap id per eye (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:324-335`;
`hw_entrypoint.cpp:166`), and the colormap pass runs inside the eye loop
(`hw_entrypoint.cpp:198`; `src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:1139-1145`,
`:534-548`). So it **works in VR**, at one full-screen pass per eye. `A_LightInverse` (`actor.zs:784`)
takes the same path with the inverse map (`hw_drawinfo.cpp:324-329`). A fixed colormap also turns bloom
off (`hw_postprocess.cpp:78`).

### 7.6 The shader route

`Shader` / `PPShader` (post-process shaders, their uniforms, and which targets run per eye) are in
`12_MODEL_LOOKS` §12. Summary for effect work: targets `beforebloom` and `scene` run per eye
(`hw_postprocess.cpp:1132-1146`); `screen` does not run in VR.

---

## 8. Light-based effects

- **`A_Light(n)`, `A_Light0/1/2`** set `player.extralight` (`actor.zs:780-783`). The renderer reads it as
  `extralight * gl_weaponlight` (`src/rendering/hwrenderer/scene/hw_lighting.h:17-20`) and adds it to wall
  and sprite light (`hw_sprites.cpp:111`; `hw_walls.cpp:136`). There is no VR branch in that path, so it
  works the same in the headset. But `gl_weaponlight` is **0 by default in this fork** (`hw_lighting.cpp:37`),
  so the classic muzzle brightening does nothing on a stock install. The value is copied from the camera's
  player each frame (`r_utility.cpp:1144`), so it only ever affects that player's own view.
- **Short dynamic lights.** `A_AttachLight` / `A_AttachLightDef` / `A_RemoveLight` (`actor.zs:1336-1338`)
  and GLDEFS frame lights give a real flash on walls and sprites. They need `gl_lights`, default off
  (`src/g_cvars.cpp:76`); with it off the level reports no dynamic lights at all (`src/d_main.cpp:411-415`).
  API and cost are in `12_MODEL_LOOKS` §8.
- **Sector flicker and strobe from script**: line specials through `Level.ExecuteSpecial`, and direct
  writes to sector light level. See `20_MAPS_LEVELS` §4, §5 and §8.2. A sector light change costs nothing
  extra to draw and needs no cvar, which makes it the only flash that is certain to show on a stock
  install. `Level.ForceLightning` (§5.7) is the one-call version.
- **`+BRIGHT` frames and `SPF_FULLBRIGHT`** are the other certain route: the effect itself is drawn at
  full light even though it lights nothing around it (`hw_sprites.cpp:1492-1497`).

---

## 9. Trails, beams, ropes and ribbons

**There is no line, beam or ribbon primitive.** Searches: `grep -rniE "native.*(beam|ribbon|trail)"
wadsrc/static/zscript` gives 0 hits; the only line drawers are 2D `Screen.DrawLine` and
`Screen.DrawThickLine` (`wadsrc/static/zscript/engine/base.zs:565-567`), which draw on the HUD quad in VR
(§7). The engine's own beam, the rail trail, is a row of particles (`p_effect.cpp:758-905`).

The three stock builds, with cost from the code:

| Build | How | Per frame per eye | Per tic | Limits |
|---|---|---|---|---|
| **Stretched model** | one actor with a unit-length beam model, scaled along its axis and aimed with angle and pitch | 1 draw per mesh surface; translucent if styled (`12_MODEL_LOOKS` §5) | one actor tick | straight only; texture stretches unless the skin scrolls or tiles; scale and angle are not interpolated between tics (`12_MODEL_LOOKS` §15) |
| **Particle chain** | N particles laid along the segment each tic with lifetime 1-2, or one `RailAttack` with zero damage and a `spawnclass` or sparse colours | N draws, N sorts | N pool allocations, N subsector lookups (`p_effect.cpp:324`) | pool cap (§3.4); dotted look unless N is high; extrapolated, so a moving beam smears by one tic |
| **VisualThinker chain** | N persistent thinkers you reposition each tic (set `Pos`, call `UpdateSector`) | N draws, N sorts | N script `Tick` calls or one manager loop | interpolated between tics (`p_effect.cpp:1204-1211`); no cap; you own cleanup; saved with the game |

Choosing: a rigid laser or tether is the stretched model (cost S). A curved rope is a VisualThinker chain
of 8-16 round sprites (cost M) because the points are interpolated and persistent. A one-shot tracer or
lightning bolt is a particle chain (cost S-M) because it needs no cleanup. A sword trail is 6-10
VisualThinkers or particles spawned at the blade tip each tic with a 6-10 tic fade; the hand pose is
sampled per tic (see `_BASELINE_FACTS` §3), so the arc is a polyline of 35 Hz samples.

A zero-damage rail as a beam tool: `damage` 0 still runs the full trace, spawns and destroys a puff, fires
the `WorldRailgunFired` event and can spawn decals (`p_map.cpp:5735`, `:5817-5820`, `:5838`, `:5850`); it
skips only the fire haptic (`p_map.cpp:5692`). It is a heavier call than it looks.

```
// ZScript. One segment of a particle beam between two points, redrawn every tic by the caller.
static void RSBeam(Vector3 a, Vector3 b, TextureID tex, color col)
{
    Vector3 d = b - a;
    double len = d.Length();
    if (len < 1) return;
    int n = clamp(int(len / 12), 1, 48);       // one dot per 12 units, capped
    FSpawnParticleParams p;
    p.color1 = col;
    p.texture = tex;
    p.style = STYLE_Add;
    p.flags = SPF_FULLBRIGHT;
    p.lifetime = 2;
    p.size = 10;
    p.sizestep = 0;
    p.vel = (0, 0, 0);
    p.accel = (0, 0, 0);
    p.startalpha = 1;
    p.fadestep = 0;
    p.startroll = 0; p.rollvel = 0; p.rollacc = 0;
    for (int i = 0; i <= n; i++)
    {
        p.pos = a + d * (double(i) / n);
        Level.SpawnParticle(p);
    }
}
```

---

## 10. Netplay and save games

| Thing | Saved? | Same on every machine? | Citation |
|---|---|---|---|
| Pool particles | no | no (local cap, unsynced RNG, local-render gate) | §3.5 |
| VisualThinkers | yes, all fields including flags and animation state | yes if spawned from play code and moved deterministically | `p_effect.cpp:1350-1383` |
| Decals | yes | not guaranteed | §6.7 |
| Quakes | yes, except three fields | yes (a play thinker; damage uses a named RNG, `a_quake.cpp:193-196`) | `a_quake.cpp:84-104` |
| `A_SetBlend` fades | yes | yes (per player) | `a_flashfader.cpp:84-91` |
| `cl_` effect cvars | local config | no | `p_mobj.cpp:164-167`; `p_effect.cpp:61` |
| Puff, blood, trail, debris actors | yes | yes: they are spawned even when a `cl_` cvar hides them | `p_mobj.cpp:6380`, `:6499`, `:4052` |

Rules that follow:

1. Never let gameplay depend on a particle, a decal, or the value of a `cl_` or `r_` effect cvar.
2. A VisualThinker is `play` data (its base class is `Thinker`, declared `play` at `doombase.zs:149`). Spawn
   and move it from play code. A ui hook cannot write to it; the scope rules are in `14_ZSCRIPT_LANGUAGE` §8.
3. A VisualThinker spawned only for one player's eyes (for example, only when `consoleplayer` matches)
   makes the thinker lists differ between machines, and any synced random call inside such a thinker's
   `Tick` then runs on one machine only. Spawn on all machines, and use unsynced randomness for looks.
   What the consistency check covers is in `22_NETPLAY_SYNC` §2, §5 and §12; it was not re-derived here.
4. After a load, particles are gone and VisualThinkers are back. An effect that mixes both must cope with
   only half of itself surviving.
5. On the first tic after a load no frame has been drawn, so anything that positions an effect from the
   hand fields reads whatever the save or spawn left there until the first frame; in a netgame the local
   pawn is also re-run by prediction. `22_NETPLAY_SYNC` §7 and §8 and `23_SAVEGAMES` §9 cover both.

---

## 11. Effect budgets on Quest (from the code, not measured)

What one live instance costs. "Per eye" items are paid twice per frame (`hw_entrypoint.cpp:146-210`), at
the display rate. "Per tic" items are paid 35 times a second.

| Primitive | Per tic (CPU) | Per frame, per eye (CPU) | Per frame, per eye (GPU) | What stops you |
|---|---|---|---|---|
| **Plain particle** | native update plus one BSP point lookup (`p_effect.cpp:303-324`) | one `ProcessParticle` (`hw_sprites.cpp:1443-1630`), 4 vertices (`hw_sprites.cpp:595`), a place in the sorted translucent list, state setup; plus a light-list walk if dynamic lights are on (`hw_sprites.cpp:177-185`) | 1 untextured draw call (`hw_sprites.cpp:239`, `:297`), blended, no depth write | `r_maxparticles`: **4000 cvar default**, **65535 hard** (§3.4). New ones are dropped silently |
| **Textured particle** | same | same, plus a material bind per particle (`hw_sprites.cpp:238`) | 1 textured draw call; fill cost grows with `size` squared | same pool |
| **VisualThinker** | native `Tick`: two BSP point lookups at most and portal checks (`p_effect.cpp:1161-1186`), plus your script | same path as a particle (`hw_sprites.cpp:1635-1705`); once per frame the list is walked (`p_effect.cpp:217-224`) | 1 textured draw call, always in the translucent list (`hw_sprites.cpp:1704`) | **no cap.** Only your own bookkeeping, and memory |
| **Flat-sprite actor** | a full `AActor::Tick` (`p_mobj.cpp:3910`) and its state machine | the actor sprite path, a flat quad with depth bias (`hw_sprites.cpp:376-407`) | 1 draw call; translucent list unless it is a model or wall sprite (`hw_drawlistadd.cpp:145-152`) | no cap |
| **Decal** | nothing, unless it has an animator (one thinker, `a_decalfx.cpp:66`) | clipped to its wall when that wall is drawn (`hw_decal.cpp:200-432`) | 1 draw call, own material bind (`hw_decal.cpp:79`, `:99`) | `cl_maxdecals`: **20 cvar default**, so 19 alive (§6.3); no hard limit |
| **Short dynamic light** | light relinking when it appears, moves or dies (`12_MODEL_LOOKS` §8) | every lit wall, flat, sprite and particle in range does extra light work (`hw_sprites.cpp:177-185`; `hw_walls.cpp:571-574`) | per-pixel light loop on lit surfaces | `gl_lights` **off by cvar default** (`g_cvars.cpp:76`): the light may not exist for the player at all |
| **Blend / `Dim`** | none | one queued quad | 1 full-eye blended quad | the four fade scalars default to 0 (§7.2) |

Global limits that are hard, not cvars:

- 65535 pool particles (`p_effect.h:106`; `g_cvars.cpp:129-130`).
- 2,000,000 vertices in the per-frame vertex buffer, less a 500-vertex reserve; exceeding it is a fatal
  error, not a dropped sprite (`src/common/rendering/hwrenderer/data/flatvertices.h:78-79`;
  `src/common/rendering/hwrenderer/data/flatvertices.cpp:150-158`). At 4 vertices a sprite this is far
  above anything a Quest can draw, so it is not the limit you will meet first.

**Budgeting an explosion.** Draw calls are the scarce thing, because nothing is batched (fact 1). Count
them: every live particle, VisualThinker, flat sprite and visible decal is one call per eye. An explosion
made of 40 textured particles, 6 VisualThinker smoke puffs, 1 flat scorch actor and 1 wall decal is 48
extra draws per eye, 96 per frame, for as long as they live. The same look from 8 large textured
particles and 3 smoke puffs is 22 per frame. Prefer few, large, animated sprites to many small ones;
overdraw of large additive quads is the second cost, so keep lifetimes short. Three such explosions on
screen multiply everything by three.

Rules of thumb that follow from the code paths (confirm on device):

1. Give every effect a hard lifetime. Particles have one built in; VisualThinkers and actors do not.
2. Put a per-mod ceiling on live VisualThinkers and effect actors (a counter in a static thinker), because
   the engine has none.
3. Use `SPF_FULLBRIGHT` on effect particles. It skips the per-particle dynamic light walk
   (`hw_sprites.cpp:177`) and looks the same with `gl_lights` on or off.
4. Never spend pool on things off screen for long: a particle still thinks when no one sees it
   (`p_effect.cpp:284-345` has no visibility test). Drawing, by contrast, is skipped for subsectors the
   BSP walk does not reach (`src/rendering/hwrenderer/scene/hw_bsp.cpp:836-846`).
5. Decals are close to free to keep but you only get 19. Spend them on the player's own impacts.
6. Prefer replacing `BulletPuff`, `Blood` and `RocketSmokeTrail` with lighter classes over adding effects
   on top: those actors are spawned regardless (§5.1-§5.3).

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| More than 65535 particles, or a mod-set pool size | 16-bit pool links (`p_effect.h:98`, `:106`); the size is a player cvar (`g_cvars.cpp:125`) | fewer, larger textured particles; VisualThinkers |
| Particle collision, bounce, splash on landing | no collision in `P_ThinkParticles` (`p_effect.cpp:284-345`) | VisualThinker that tests `CurSector` floor height in `Tick`; or a light actor |
| Particles that survive a save | not serialized (0 hits for "article" in `src/p_saveg.cpp`) | VisualThinkers for anything that must persist |
| Reading a particle back, or a count of live particles | no accessor declared (`doombase.zs:560` returns nothing) | keep your own counters |
| Batched particle rendering | one `state.Draw` per sprite (`hw_sprites.cpp:297`) | fewer instances; sprite sheets through ANIMDEFS |
| Soft particles, depth-aware fade | sprites are drawn with no depth sampler; see `12_MODEL_LOOKS` §17 | additive styles, small sizes near walls |
| Non-uniform or stretched particles (streaks) | one `size` (`p_effect.h:91`) | VisualThinker with `Scale` and `Roll` |
| VisualThinker as flat or wall sprite | flat and wall branches require an actor (`hw_sprites.cpp:376`, `:427-430`, `:1461`) | `+FLATSPRITE` / `+WALLSPRITE` actor |
| Floor and ceiling decals | decals belong to a `side_t` (`a_sharedglobal.h:53`) | `+FLATSPRITE` actor (§6.6) |
| Decals on two-sided middle textures | `StickToWall` returns no texture for that case (`a_decals.cpp:330`) | wall-sprite actor in front of the texture |
| Building or editing a decal template at run time | `DecalBase` is an empty struct (`doombase.zs:962`) | define every variant in DECALDEF; pick by name or group |
| A decal handle, or removing one decal from script | `A_SprayDecal` returns nothing (`actor.zs:1315`) | `fader` animators for lifetime |
| A guaranteed decal budget | `cl_maxdecals` is the player's (`g_cvars.cpp:102`) | the permanent-decal hack (§6.5), rationed |
| A beam, ribbon or line in the world | no such native (0 hits, §9) | the three builds in §9 |
| Zoom in the headset | OpenXR projection ignores FOV (`hw_openxrdevice.cpp:229-237`) | camera texture on a scope model |
| Engine crosshair in the headset | drawer returns in VR (`shared_sbar.cpp:1000`) | a laser or reticle sprite in the world |
| Camera shake the mod can count on | multiplied by `r_quakeintensity`, default 0 (`r_utility.cpp:116`, `:1066`) | haptics through the quake path; shake the weapon model instead |
| Pain, pickup or powerup tint the mod can count on | scaled by player cvars that default to 0 (`v_blend.cpp:58-61`) | `A_SetBlend`, or `Screen.Dim` from `RenderOverlay` |
| Shaped full-eye overlays from `Screen` calls | only colour-only quads are flagged full-eye (`v_2ddrawer.cpp:1006-1009`; `hw_draw2d.cpp:125-132`) | post-process shader, target `scene` |
| `A_SpawnDebris`-style burst without actors | all burst helpers call `Spawn` (`p_actionfunctions.cpp:1626`, `:2029`) | write the burst with particles or VisualThinkers |

---

## Not settled

1. **Is the blend drawn twice per eye?** `V_DrawBlend` is called inside the eye loop, once per eye
   (`hw_entrypoint.cpp:200-201`), and each call queues its quads into the one shared 2D list
   (`v_draw.cpp:1742`; merge rule at `src/common/2d/v_2ddrawer.cpp:222-236`). The flush then draws every
   "outside 2D" command into each eye (`gl_postprocess.cpp:130-145`). By code reading, each eye therefore
   gets two copies of the blend, so a 0.3 alpha flash looks like about 0.51. Settle it: call
   `A_SetBlend("FF 00 00", 0.3, 70)` in the headset and compare against a 0.3 `Screen.Dim` from
   `RenderOverlay`.
2. **Does the permanent-decal subclass work as read?** §6.5 depends on `BeginPlay` being able to set
   `args` before the native runs, and on the 64-unit backward trace finding the wall. Settle it: the
   example class in a test map, 30 spawns, then check they outlive 30 more shotgun blasts.
3. **Decals on polyobject walls.** The decal code has no polyobject branch (§6.4). Whether a decal on a
   moving or rotating polyobject stays attached and draws correctly was not traced through the polyobject
   seg code. Settle it: shoot a rotating polyobject door.
4. **Real cost per particle and per VisualThinker on a Quest 2 and 3.** All costs here are path lengths.
   Settle it: a test map that spawns N textured particles per tic and reports frame time at N = 250, 500,
   1000, 2000, 4000, with `gl_lights` off and on.
5. **Values of the effect cvars on a real install after first launch.** This report gives source defaults,
   and the stock command line sets none of them (`QuestZDoom:assets/commandline.txt:1`). A config file
   written by an earlier version, or a menu preset, could differ. Settle it: print `cl_maxdecals`,
   `cl_rockettrails`, `r_maxparticles`, `r_quakeintensity`, `gl_weaponlight`, `blood_fade_scalar` and
   `gl_lights` on a fresh install. `24_CVARS` §4 says where the values are stored.
6. **`SetRenderStyle` under the JIT versus the interpreter.** The two entry points differ in range
   checking (§4.3). Settled for Quest: the JIT is not built there (`14_ZSCRIPT_LANGUAGE` §15.4; search:
   `grep -rn HAVE_VM_JIT mobile` gives 0 hits), so the unchecked entry point is the one used. It only
   matters for an invalid style value, so do not pass one.
7. **What `damageMultiplier`, `thrustMultiplier` and `damage` hold after loading a save with a live
   quake** (§7.1). Settled from the source: zero, so no thrust and 1 damage per hit (§7.1). Not run.
   Confirm on device: save during a long damaging quake and load.
8. **`SPF_ALLOWSHADERS` on a VisualThinker in particle mode.** In particle mode the texture is an engine
   particle texture or none (`hw_sprites.cpp:1533-1561`), so there is nothing mod-defined for a shader to
   attach to; not tested.
9. **Whether ui code may call `Level.SpawnParticle`.** It is declared with no scope word
   (`doombase.zs:560`) inside a struct whose other members carry explicit `play`, `ui` or `clearscope`
   words. The compiler's treatment of that case is in `14_ZSCRIPT_LANGUAGE` §8; it was not compiled here.
   Settle it: one call from `RenderOverlay` and see whether the script loads.

---

## Conflicts with other reports

1. **`12_MODEL_LOOKS` §13** lists `SPF_RELATIVE` as "offsets follow the actor's angle" among the
   `Level.SpawnParticle` flags. The `REL` flags are only read by the two action functions
   (`p_actionfunctions.cpp:1677-1700`, `:1738-1761`); the `Level.SpawnParticle` thunk ignores them
   (`vmthunks_actors.cpp:2280-2287`).
2. **`12_MODEL_LOOKS` §13** says of `SPF_FACECAMERA` only that it exists. With the fork's default
   `gl_billboard_faces_camera` true, the flag and `SPF_NOFACECAMERA` change nothing
   (`hw_sprites.cpp:93`, `:415-418`).
3. **`12_MODEL_LOOKS` §13** describes a VisualThinker as having "particle mode" and a render style without
   limits. Two limits found here: it is always drawn in the translucent list whatever its style
   (`hw_sprites.cpp:1704`; `hw_drawlistadd.cpp:145-148`), and it cannot be a flat or wall sprite
   (`hw_sprites.cpp:376`, `:1461`). The same section suggests "a `+FLATSPRITE` actor or VisualThinker"
   for a blob shadow; only the actor can lie flat.
4. **`99_OVERLOOKED` §1a** says the quake haptic is the OpenVR path and cites the OpenVR haptics function. On the Quest build the mode is the OpenXR one and the same call reaches the
   controllers through `hw_openxrdevice.cpp:755-757` and
   `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:392-394`. The recipe in that section stands;
   the backend caveat does not apply to Quest.
5. **`12_MODEL_LOOKS` §14** says "`A_SprayDecal` only finds walls". That is right
   (`a_decals.cpp:853-859`); this report adds that two-sided middle textures are also excluded
   (`a_decals.cpp:330`), which §14 does not say. Not a contradiction, a narrowing.
6. **`15_EVENTS` §5.10** says "everything a render hook draws lands on that HUD quad". That is wrong
   for `Screen.Dim`. `DoDim` flags its quad "outside 2D" whenever the mode is VR
   (`v_draw.cpp:1740-1742`; `v_2ddrawer.cpp:1006-1009`), the HUD-quad pass skips flagged commands and the
   full-eye pass draws only them (`hw_draw2d.cpp:125-132`), and the full-eye pass runs under the blend
   projection before `AdjustHud` (`gl_postprocess.cpp:133-143`; `hw_openxrdevice.cpp:342-361`). §5.10
   is right for every other `Screen` call. `16_RENDERING_WORLD` §10 agrees with this report.
7. **`_BASELINE_FACTS`**: no conflict found.
