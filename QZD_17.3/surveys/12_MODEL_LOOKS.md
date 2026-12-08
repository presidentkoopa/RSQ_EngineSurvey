# 12 — How far a mod can push model looks (arcade edition)

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag; `QuestZDoom:`
marks the Quest wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3` (added 2026-12-08).

**The question:** on a stock QZD 17.3 install, with only ZScript, DECORATE, MODELDEF, GLDEFS, TEXTURES,
ANIMDEFS, TRNSLATE and assets, how far can a mod push the look of a model for an arcade game? What is
impossible without REMA?

**How to read this.** Each capability is labelled the way the rest of this survey does it:
**EXISTS** (shipped, works as is), **BUILDABLE** (works with mod code), **HACK** (works, but through a
side door with a cost) or **WALL** (the engine cannot do it; the missing piece is named). Cost is **S / M / L**
for Quest standalone. No device timings were taken for this report. Costs come from reading what the
code does per frame and per eye.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Swap a model's whole skin at runtime | EXISTS | S | §2 |
| 2 | Swap one surface's skin at runtime | EXISTS (only if no whole-model skin is set) | S | §2 |
| 3 | Swap the whole MODELDEF of one actor at runtime | EXISTS | S | §2 |
| 4 | Show or hide an extra mesh on the same actor | EXISTS (`CMDL_HIDEMODEL`) | S per mesh | §2 |
| 5 | Recolor a **truecolor** skin with a translation | EXISTS, **lossy**: snapped to the 256-color game palette, alpha cut to 1 bit | S draw, M first-use hitch | §3 |
| 6 | Recolor an **8-bit indexed** skin or a voxel with a translation | EXISTS, exact palette-slot swap | S | §3, §4 |
| 7 | Palette-swap a voxel at full color by swapping its 16x16 palette skin | EXISTS | S | §4 |
| 8 | Brightmaps and glowmaps on model skins | EXISTS (switched off in most translucent styles) | S | §6 |
| 9 | Normal, specular, PBR materials on models | EXISTS (needs dynamic lights; GLES backend uses normal lighting only) | M | §6 |
| 10 | Custom material (fragment) shaders on model skins | EXISTS | M | §7 |
| 11 | Shader that moves vertices (wobble, extrude, wind) | **WALL** | — | §7.4 |
| 12 | Per-actor uniforms into a material shader | **WALL**; six side channels exist (HACK) | — | §7.5 |
| 13 | Render styles on models: Translucent, Add, Stencil, TranslucentStencil, AddStencil, Shaded, AddShaded, Multiply, InverseMultiply, ColorBlend | EXISTS; all leave the depth buffer unwritten | M | §5 |
| 14 | Subtract on models | Probably works (code reading); confirm in headset | M | §5 |
| 15 | Fuzzy / OptFuzzy on models | Degraded: the fuzz shader is dropped, you get plain translucency | M | §5 |
| 16 | Dynamic lights lighting models per pixel | EXISTS, but `gl_lights` defaults **off** in source | M-L | §8 |
| 17 | Models casting shadows | **WALL** | — | §8 |
| 18 | IQM skeletal animation, named clips, blending, live frame rate, freeze | EXISTS (`version "4.12"`+) | M (CPU, per eye) | §9 |
| 19 | Read or write a bone from ZScript | **WALL** | — | §9.4 |
| 20 | Extra meshes that ride model 0's skeleton | EXISTS (`ModelsAreAttachments`) | S | §9.3 |
| 21 | Decals on models | **WALL** | — | §14 |
| 22 | A ZScript-drawn canvas texture as a model skin | API EXISTS; unverified on Quest (corrected 2026-12-08; see 19_HUD_UI §10) | S-M | §11 |
| 23 | A live camera texture as a model skin | EXISTS | L (a second scene render) | §11 |
| 24 | Post-process shaders in VR | EXISTS for targets `beforebloom` and `scene` (per eye); `screen` never runs in VR | M per shader | §12 |
| 25 | Post-process with scene depth or eye index | **WALL** | — | §12 |
| 26 | Textured, rolled, shader-capable particles; VisualThinkers | EXISTS | S-M | §13 |
| 27 | Vertex colors from the model file | **WALL** (not uploaded) | — | §7.4 |
| 28 | Translucent model that writes depth / sorts per triangle | **WALL** | — | §5.2 |
| 29 | Per-actor brightness pulse without lights (`LightLevel`) | EXISTS | S | §15 |
| 30 | Render-only offset, extra yaw, live scale | EXISTS (not interpolated between tics) | S | §15 |

---

## 1. Six facts that shape every look

1. **One actor has one render style, one translation and one flag set, shared by every mesh it draws.**
   `RenderFrameModels` passes one `translation` to every model index (`src/r_data/models.cpp:613-637`), the
   flags come from one frame definition (`models.cpp:75`, `:1246-1249`), and the style is the actor's
   (`src/rendering/hwrenderer/scene/hw_sprites.cpp:1231`). An additive aura shell on an opaque body is two
   actors, or one actor with a shader trick (§7, §16).
2. **Any style other than Normal sends the whole model to the translucent pass.** A model whose style is
   not the default is forced to `STYLEHW_NoAlphaTest` (`hw_sprites.cpp:1343-1351`) and so to the translucent
   list (`hw_sprites.cpp:1432`). That pass turns depth writes off
   (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:603`) and the model draws back-face culled
   (`src/rendering/hwrenderer/hw_models.cpp:66-69`). Concave models can show sorting errors.
3. **Material shaders are fragment-only, per texture, and take no uniforms.** Every material shader is
   compiled against `shaders/glsl/main.vp` (`src/common/rendering/gl/gl_shader.cpp:721`); mod code is only
   spliced into the fragment program (`gl_shader.cpp:430-499`). The GLDEFS material block has no `uniform`
   keyword (`src/r_data/gldefs.cpp:1311-1421`). Per-actor data arrives only through side channels (§7.5).
4. **A translation on a truecolor skin snaps it to the game palette.** The translated path converts the
   image to 8-bit (`src/common/textures/image.cpp:205-212`), and a truecolor PNG goes through
   `RGBToPalette`, which also makes alpha 1-bit (`src/common/textures/formats/pngtexture.cpp:486-541`,
   `src/common/textures/imagehelpers.h:83`).
5. **Everything is done twice in VR.** The eye loop re-runs the whole scene per eye
   (`src/rendering/hwrenderer/hw_entrypoint.cpp:145-208`), and bone matrices are computed inside the model
   draw (`models.cpp:567-575`), not cached. Bones, light gathering and draw calls all double.
6. **Four player switches can turn your look off.** `gl_lights` defaults false (`src/g_cvars.cpp:76`),
   `gl_customshader` can drop material shaders (`src/common/textures/hw_material.cpp:33`, `:136-152`),
   `gl_custompost` can drop post-process shaders
   (`src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:902-908`), and
   `gl_sprite_distance_cull` (default 2000, `src/rendering/hwrenderer/scene/hw_sprites.cpp:763`) culls
   models too, because its test runs before the model lookup (`hw_sprites.cpp:786-787`, lookup at `:885`).
   (Fourth switch added 2026-12-08; see 16_RENDERING_WORLD, Conflicts item 3.) The stock light
   definitions in `lights.pk3` are also not loaded by default (`autoloadlights` false,
   `src/d_main.cpp:307`, `:2127-2132`); a mod's own GLDEFS lights are unaffected (added 2026-12-08; see
   29_LUMPS, Conflicts item 5). Every look needs a fallback that still reads.

---

## 2. Skins, surfaces, meshes and MODELDEF swaps

**What it does.** MODELDEF gives each actor up to N model slots, each with a mesh, a skin, per-surface
skins and an optional separate animation file. `A_ChangeModel` overrides any of these per actor at
runtime.

**MODELDEF keywords** (parsed at `models.cpp:735-1141`): `Path`, `Model n`, `Animation n`, `Skin n`,
`SurfaceSkin n s`, `Scale`, `Offset`, `AngleOffset/PitchOffset/RollOffset`, `BaseFrame`,
`FrameIndex`/`Frame`, and the flags in §10. At least four slots always exist (`models.cpp:772-776`,
`src/common/models/model.h:31`), each model may have 32 surfaces (`model.h:30`).

**Order matters.** Each `FrameIndex` line pushes a copy of everything parsed so far
(`models.cpp:1084-1098`), and `BaseFrame` does the same (`models.cpp:1021-1030`). Put flags and skins
before the frames they should apply to.

**The runtime call** (`wadsrc/static/zscript/actors/actor.zs:1232`, native at
`src/playsim/p_actionfunctions.cpp:5433-5578`):

```
A_ChangeModel(name modeldef, int modelindex = 0, string modelpath = "", name model = "",
              int skinindex = 0, string skinpath = "", name skin = "", int flags = 0,
              int generatorindex = -1, int animationindex = 0, string animationpath = "", name animation = "")
```

- `modeldef`: draw this actor with another class's MODELDEF (`p_actionfunctions.cpp:5484`; used by
  `FindModelFrame` at `models.cpp:1219-1224`). One call swaps a whole look, frames and all.
- `model` + `modelindex`: replace or add a mesh. A slot past the MODELDEF count is appended
  (`p_actionfunctions.cpp:5488-5520`) and drawn (`models.cpp:409-415`).
- `CMDL_HIDEMODEL`: stores model id -2 (`p_actionfunctions.cpp:5481`), and the slot is skipped
  (`models.cpp:446-449`). Pass the model name again to show it.
- `skin` + `skinindex`: the whole-model skin of slot `skinindex` (`p_actionfunctions.cpp:5558-5573`;
  read per slot at `models.cpp:492-500`). Use `skinindex == modelindex`.
- `CMDL_USESURFACESKIN`: `skinindex` becomes a surface number (`p_actionfunctions.cpp:5504-5538`).
- `generatorindex`: take the frame number from another slot (`models.cpp:466-484`). **Use it when you add
  an MD3 slot past the MODELDEF count.** Without it the slot's frame is -1 (`models.cpp:434`) and the MD3
  draw returns early (`src/common/models/models_md3.cpp:350`).
- Called from a weapon state it changes the weapon, which is what the HUD model reads
  (`p_actionfunctions.cpp:5469`; `models.cpp:282-285`). That is how a held gun changes look.

**Precedence trap.** A whole-model skin wins over surface skins. The MD3, IQM and OBJ loaders only look
at surface skins when no whole-model skin is set (`models_md3.cpp:359-374`,
`src/common/models/models_iqm.cpp:479-495`, `src/common/models/models_obj.cpp:641-653`). A surface with no
skin at all is not drawn (`models_md3.cpp:371-374`, `models_iqm.cpp:491-494`).

**Animated skins.** Skins are fetched with animation on (`models.cpp:584`, `models_md3.cpp:364`,
`models_iqm.cpp:485`), so an ANIMDEFS-animated texture animates on a model with no script.

**Name lookup.** A skin name is first tried as `path+name`, then as a texture name
(`src/common/models/model.cpp:116-125`). Any TEXTURES, ANIMDEFS canvas or camera texture can be a skin.

**Minimal example (ZScript):**

```
// Pain: swap to a pre-made red-hot skin for 3 tics, then back.
Pain:
    DRON A 3 A_ChangeModel("", 0, "", "", 0, "models/rs/drone", "drone_hot.png");
    DRON A 0 A_ChangeModel("", 0, "", "", 0, "models/rs/drone", "drone.png");
    Goto See;
```

**Precache, or it hitches.** Level precache marks only skins named in the MODELDEF frames of classes in
the level (`src/rendering/hwrenderer/hw_precache.cpp:151-179`) and frees the vertex buffers of every other
model (`hw_precache.cpp:207-212`). A skin or mesh first named by `A_ChangeModel` is loaded when the call
runs (`model.cpp:150-239` reads and parses the file) and uploaded on first draw (`models.cpp:585`).
**Trick:** give the class a state it never enters, and map that state's frames in MODELDEF to every
alternate skin and mesh. Precache walks every state of the class (`hw_precache.cpp:157-179`), so they load
with the level.

**Quest cost: S.** A skin swap changes which texture is bound. Each extra visible mesh is one more draw
per surface per eye.

---

## 3. Translations (palette recolor)

**What it does.** The actor's `Translation` (`actor.zs:223`) remaps the diffuse texture of every model it
draws, unless the frame has `IgnoreTranslation` (`models.cpp:77-79`, `:885-888`). It reaches the GPU as the
material's translation (`hw_models.cpp:128-131`), and only layer 0 (the diffuse) is translated: the
brightmap, glowmap, normal and custom shader layers are bound untranslated
(`src/common/rendering/gl/gl_renderstate.cpp:350-361`).

**How truecolor skins are recolored (open question 1, settled).** It is a palette remap, not a luminance
remap:

1. A translation becomes a remap table (`src/common/textures/texture.cpp:357-359`).
2. The image is fetched through `GetCachedBitmap(remap)`, which calls `CopyTranslatedPixels`
   (`image.cpp:205-212`), which asks the image for **8-bit pixels** (`image.cpp:180-185`).
3. A truecolor PNG makes its 8-bit pixels with `RGBToPalette` (`pngtexture.cpp:486-541`): each texel is
   looked up in a 64x64x64 table of nearest game-palette colors, and any texel under alpha 128 becomes
   index 0 (`imagehelpers.h:74-85`).
4. The remap table's `Palette` turns each index into a full 24-bit color (`texture.cpp:362`).

So a translated truecolor skin is banded to 256 colors and loses soft alpha. Luminosity translations exist
(`src/common/engine/palettecontainer.h:117-128`) but are built only for fonts
(`src/common/fonts/v_font.cpp:606-670`); actors never get one.

**The exact way: author skins as 8-bit indexed PNGs in the game palette.** A paletted PNG is remapped
through its own palette to the nearest game index (`pngtexture.cpp:436-446`, `:372`). If its palette is the
game palette, every index survives, and a translation then maps each index to any 24-bit color. That is
the NES and arcade palette-swap model exactly: indices are color slots.

**Making translations.**

- TRNSLATE lump, named, at load (`src/r_data/r_translate.cpp:738-800`). Ranges support color ramps,
  desaturation, colorize and tint (`src/common/engine/palettecontainer.cpp:470-781`).
- ZScript `A_SetTranslation('Name')` (`actor.zs:1313`), or assign `Translation` directly.
- Runtime tables: `Translation t; t.colors[i] = ...; TranslationID id = t.AddTranslation();`
  (`wadsrc/static/zscript/engine/base.zs:951-958`, native `r_translate.cpp:829-841`). The 24-bit colors are
  kept (`r_translate.cpp:834`). Identical tables are merged (`palettecontainer.cpp:285-302`), with a cap of
  65535 per slot (`palettecontainer.cpp:296-299`).

```
// TRNSLATE
RSTierRed    = "112:127=[255,80,80]:[40,0,0]"
RSTierGold   = "112:127=[255,230,120]:[60,40,0]"
RSPetrified  = "0:255=%[0.0,0.0,0.0]:[1.3,1.3,1.3]"

// ZScript
A_SetTranslation('RSTierGold');
```

**Gotchas.**
- The translation applies to **all** meshes of the actor (fact 1). A truecolor body plus an indexed shell
  both get translated, and the body bands.
- Each (texture, translation) pair is its own GPU texture (`src/common/textures/hw_texcontainer.h:62-100`),
  built on the CPU the first time it is drawn (`src/common/rendering/gl/gl_hwtexture.cpp:338`,
  `texture.cpp:326-419`). Precache only builds untranslated model skins (`hw_precache.cpp:165-168`). The
  first hit flash with a new translation decodes and uploads the whole skin: a visible hitch with large
  skins.

**Quest cost: S** per draw once built. **M** one-time hitch per pair. Memory: one full texture copy per
pair.

---

## 4. Voxels

**What it does.** VOXELDEF voxels and KVX files named in MODELDEF are drawn as models
(`models.cpp:658-713`, `model.cpp:220-231`). MODELDEF can load UE1 `.3d`, OBJ, DMD, MD2, MD3, IQM, and
falls back to KVX (`model.cpp:173-231`).

**The 16x16 palette skin.** A voxel mesh's UVs point into a 16x16 texture, one texel per palette index:
`u = ((col & 15) + 0.5) / 16`, `v = ((col / 16) + 0.5) / 16`
(`src/common/models/models_voxel.cpp:212-213`). VOXELDEF voxels use a generated texture of their own
palette (`models_voxel.cpp:166`, `models.cpp:677`). **So a 16x16 truecolor PNG used as the voxel's skin is
a full-color palette swap with no quantization.** For a MODELDEF voxel, set it with `Skin 0` or swap it
with `A_ChangeModel`. A VOXELDEF voxel goes through the same override path (`models.cpp:492-500`), but this
was not run; check it once.

**Translations on voxels** remap the voxel palette after snapping each voxel color to the game palette
(`models_voxel.cpp:89-104`). Cheap, since the texture is 16x16.

**Lighting.** VOXELDEF voxels never get per-pixel dynamic light (`hw_sprites.cpp:567`). They get one
averaged light color instead (`hw_sprites.cpp:177-184`). KVX loaded through MODELDEF is not flagged as a
voxel frame (`models.cpp:670` sets the flag only for VOXELDEF), so it is lit per pixel.

**Player switch:** `r_drawvoxels` (`models.cpp:58`, `:1171`).

**Quest cost: S.** Voxel meshes are large in triangles; that is their real cost.

---

## 5. Render styles, fill color, alpha (open question 2 and 10)

### 5.1 What each style does on a model

All styles are set with `A_SetRenderStyle(alpha, STYLE_x)` (`actor.zs:1220`, native
`p_actionfunctions.cpp:1467-1476`), the DECORATE `RenderStyle` property
(`src/scripting/thingdef_properties.cpp:754-773`), or `A_SetTranslucent` (`actor.zs:1219`). Style
definitions: `src/common/engine/renderstyle.cpp:44-65`. The style constants are in
`wadsrc/static/zscript/engine/base.zs:50-74`.

| Style | On a model | Citations |
|---|---|---|
| Normal | Opaque pass, writes depth, no culling unless forced. Alpha ignored. | `renderstyle.cpp:47` (`STYLEF_Alpha1`); `hw_sprites.cpp:1303-1306`, `:1319-1336`; `hw_models.cpp:66` |
| Translucent | Alpha blend, translucent pass, no depth write, back faces culled. Brightmaps and glowmaps off. | `renderstyle.cpp:52`; `hw_sprites.cpp:119-122`; `hw_drawinfo.cpp:603` |
| Add | Additive. Brightmaps stay on. | `renderstyle.cpp:53`; `hw_sprites.cpp:119` |
| Stencil | Solid silhouette in `fillcolor`. Texture color replaced by white, then multiplied by `fillcolor`. Lit by sector light unless `+BRIGHT`. Alpha forced to 1. | `renderstyle.cpp:51`; `src/common/rendering/hwrenderer/data/hw_renderstate.h:392-395`; `wadsrc/static/shaders/glsl/main.fp:194-196`, `:246-251`; `hw_sprites.cpp:1229`, `:189-193` |
| TranslucentStencil / AddStencil | Silhouette in `fillcolor`, alpha or additive. | `renderstyle.cpp:55`, `:58` |
| Shaded / AddShaded | Texture luminance becomes alpha, color is `fillcolor`. A ghost made of the skin's light areas. | `renderstyle.cpp:54`, `:59`; `hw_renderstate.h:388-391`; `main.fp:205-210` |
| Multiply / InverseMultiply / ColorBlend | Plain blend functions, no special model code. | `renderstyle.cpp:60-62`; `gl_renderstate.cpp:388-417` |
| Subtract | The code tries to downgrade it for models (`hw_sprites.cpp:220`), but that line runs **after** the style was already sent to the render state (`hw_sprites.cpp:132`). By reading, the GPU still gets reverse-subtract (`gl_renderstate.cpp:391-396`). **Test in the headset.** | as listed |
| Fuzzy / OptFuzzy | `gl_fuzztype` defaults to 8 (`hw_sprites.cpp:96`), which turns the style into Translucent at 0.99 plus a fuzz shader override (`hw_sprites.cpp:1279-1290`). Models ignore the override: the sprite path binds no texture for models (`hw_sprites.cpp:1156`, `:238`) and the model renderer passes override -1 (`hw_models.cpp:130`). Result: plain near-opaque translucency. With `gl_fuzztype 0` it is a dark 0.44-alpha shadow (`hw_sprites.cpp:142-160`). | as listed |
| SoulTrans | Alpha = `transsouls`. | `hw_sprites.cpp:1299-1302` |
| None | Not drawn. | `hw_sprites.cpp:809-813` |

`ColorAdd` substitution for bright additive things needs a sprite texture, so it never applies to models
(`hw_sprites.cpp:125-130`).

### 5.2 What every non-Normal style costs

The whole actor moves to the sorted translucent list (fact 2). No depth writes, so a translucent model
does not hide what is behind its own far side except through back-face culling. Per-triangle sorting or
order-independent transparency does not exist (**WALL**: the missing piece is a depth pre-pass or OIT for
`GLDL_TRANSLUCENT`, `hw_drawinfo.cpp:593-610`). For a 2-3 tic hit flash this is fine. For a whole level of
translucent enemies it is overdraw in both eyes.

### 5.3 Fill color and stealth

- `SetShade(color)` sets `fillcolor` (`actor.zs:708`, native `src/playsim/p_mobj.cpp:3625-3634`). DECORATE
  `StencilColor` does the same (`thingdef_properties.cpp:835`). It is read only by styles flagged
  `STYLEF_ColorIsFixed` (`hw_sprites.cpp:1229`).
- Outside those styles, `uObjectColor` is white times the sector's sprite color (`hw_sprites.cpp:189-193`).
- `MF_STEALTH` plus `StealthAlpha` (`actor.zs:255`): an invisible stealth thing still draws under stealth
  vision (`hw_sprites.cpp:809-813`), and enhanced vision raises its alpha (`hw_sprites.cpp:1363-1367`).

### 5.4 HUD (held) models

The psprite's own style, alpha, fill color and translation are applied to the held model:
`A_OverlayRenderStyle`, `A_OverlayAlpha`, `A_OverlayTranslation` (`actor.zs:1332-1334`), read at
`src/rendering/hwrenderer/scene/hw_weapon.cpp:84-101` and `models.cpp:282-283`. Brightmaps are switched off
for fill-color styles (`hw_weapon.cpp:100`). The held model draws in its own depth range
(`hw_models.cpp:84-104`). This is the place for a charging gun's glow.

**Quest cost: M** for any non-Normal style (translucent pass, overdraw, per eye).

---

## 6. Brightmaps, glowmaps, normal, specular, PBR (open question 5)

**Automatic layers by folder name.** For a skin, the engine looks for same-named files under
`materials/brightmaps/`, `materials/glowmaps/`, `materials/detailmaps/`, `materials/normalmaps/`,
`materials/specular/`, `materials/metallic/`, `materials/roughness/`, `materials/ao/`
(`src/common/textures/gametexture.cpp:150-165`, lookup `:179-211`). Model skins are full-path names, so
`models/rs/drone/drone.png` pairs with `materials/glowmaps/models/rs/drone/drone.png` (extension ignored,
`gametexture.cpp:172-177`, `:185`).

**GLDEFS material block** (`gldefs.cpp:1275-1505`):

```
material texture "models/rs/drone/drone.png"
{
    brightmap "models/rs/drone/drone_bm.png"
    normal    "models/rs/drone/drone_n.png"
    specular  "models/rs/drone/drone_s.png"
    glossiness 32
    specularlevel 1.5
}
```

Keywords: `brightmap normal specular metallic roughness ao glossiness specularlevel speed shader texture
define disablefullbright nomipmap thiswad iwad` (`gldefs.cpp:1291`, `:1314-1404`). A name containing `/`
is looked up as a file (`src/common/textures/texturemanager.cpp:248-258`), so full skin paths work.

**What they do in the shader.**
- Brightmap: added to the light, capped at 1 (`main.fp:756`). White = fullbright.
- Glowmap: mixes the light color toward the glow color by its alpha (`main.fp:751`). A tinted emissive.
- Normal + specular selects the specular shader; normal + metallic + roughness + AO selects PBR
  (`hw_material.cpp:80-97`). Normal maps use a derivative tangent frame, so models need no tangents
  (`main.fp:630-651`).

**Limits.**
- Translucent styles other than Add switch brightmaps and glowmaps off (`hw_sprites.cpp:119-122`,
  `hw_renderstate.h:410`).
- Specular and PBR only show under dynamic lights (they live in the light loop,
  `wadsrc/static/shaders/glsl/material_normal.fp:69-128`), and lights default off (§8).
- On the GLES backend (`vid_preferbackend 2`), every lit material uses the normal light shader
  (`src/common/rendering/gles/gles_shader.cpp:262-263`). The source default backend is 0: the `gl` backend
  (`OpenGLRenderer`) running on a GLES 3 context with `#version 310 es` shaders
  (`src/common/rendering/v_video.cpp:97`; `src/posix/nosdl/glvideo.cpp:118-136`;
  `src/common/rendering/gl/gl_shader.cpp:402-403`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:454-460`).
  (Corrected 2026-12-08; see 16_RENDERING_WORLD, Conflicts item 1.)
- `disablefullbright` exists to stop `+BRIGHT` from overriding the brightmap.

**Quest cost: S** for brightmap/glowmap (one more texture fetch). **M** for specular/PBR (per-light math
per pixel).

---

## 7. Custom material shaders (open question 3, 4)

### 7.1 Declaring one

Either block works. `material` picks the base type from the layers present (`gldefs.cpp:1461-1478`);
`hardwareshader` lets you name it and adds `disablealphatest` (`gldefs.cpp:1795-1878`).

```
material texture "models/rs/drone/drone_rim.png"
{
    shader "shaders/rs/rim.fp"
    speed 1.0                          // multiplies the timer
    texture RSNOISE "textures/rs/noise64.png"
    define RIM_COLOR = "vec3(1.0,0.75,0.2)"
    define RIM_POWER = "3.0"
}
```

- `texture NAME "file"` binds an extra sampler and `#define`s `NAME` to it (`gldefs.cpp:1356-1392`,
  `:1480-1483`). There are 13 sampler slots in total (`gl_shader.cpp:329-342`).
- `define` adds a `#define` (`gldefs.cpp:1393-1404`). Each different define set is a different compiled
  program (dedupe at `gldefs.cpp:1491-1502`), compiled at startup for every pass type
  (`gl_shader.cpp:864-876`). Many variants = slower first boot (a binary cache exists,
  `gl_shader.cpp:519-531`).
- The shader is attached to the **texture**. Every actor, wall or particle that uses that texture runs it.
  Keep dedicated skin files for shader looks.

### 7.2 The entry points

Write `void SetupMaterial(inout Material mat)` and optionally `vec4 ProcessLight(Material mat, vec4 color)`
(`main.fp:23-43`; compile rules `gl_shader.cpp:444-492`). Without `ProcessLight` the default is a no-op
(`wadsrc/static/shaders/glsl/func_defaultlight.fp`). Helpers available: `getTexel(uv)` (texture + texture
mode + object color + desaturation, `main.fp:185-254`), `ApplyNormalMap(uv)` (`main.fp:630-657`),
`grayscale`, `desaturate`, `rgb2hsv` (`main.fp:57-111`).

Final color = `mat.Base * clamp(light + mat.Bright, 1)` plus additive dynamic lights
(`main.fp:745-776`; `material_normal.fp:95-127`). **For a true emissive color, put the color in
`mat.Base` and set `mat.Bright = vec4(1.0)`.** `discard` works: user shaders are compiled with alpha test on
(`gl_shader.cpp:868`, `:712`) and the alpha test itself is `main.fp:878`.

### 7.3 What the shader can read

| Input | Meaning | Source |
|---|---|---|
| `vTexCoord` | UV | `main.vp:109`; `main.fp:3` |
| `vColor` | rgb = sector light x light color; **a = the actor's alpha** | `main.fp:4`; `src/rendering/hwrenderer/scene/hw_setcolor.cpp:41-57`; models carry no vertex color, so it is the constant attribute, `gl_renderstate.cpp:124` |
| `pixelpos.xyz` | world position, GL axes (x, z-up-as-y, y) | `main.vp:70` |
| `pixelpos.w` | eye-space depth | `main.vp:71` |
| `vWorldNormal`, `vEyeNormal` | skinned, interpolated normals | `main.vp:97-98` |
| `uCameraPos` | **this eye's** position, same axes as `pixelpos` | `gl_shader.cpp:232`; set per eye, `hw_entrypoint.cpp:180-181`, `hw_drawinfo.cpp:444`, `hw_drawinfo.h:220-223` |
| `ViewMatrix`, `ProjectionMatrix`, `NormalViewMatrix` | per eye | `gl_shader.cpp:227-231` |
| **`ModelMatrix`, `NormalModelMatrix`** | this model's world transform (position, yaw/pitch/roll, scale); declared in the fragment program too | `gl_shader.cpp:298-299`, `:422-424`; uploaded per draw, `gl_renderstate.cpp:193-205` |
| `timer` | seconds since the level's shader start, times `speed` | `gl_shader.cpp:345`; `gl_renderstate.cpp:136`, `:334`; `hw_entrypoint.cpp:325-331`, `:374` |
| `uObjectColor`, `uAddColor` | fill color under stencil/shaded styles, else sector sprite color; sector additive color | `gl_shader.cpp:250-253`; `hw_sprites.cpp:186-195` |
| `uLightAttr` (`uLightLevel`, fog) | sector light and fog | `gl_shader.cpp:275-286` |
| `uDynLightColor`, `uLightIndex` + `lights[]` | averaged light, or this model's per-pixel light list | `gl_shader.cpp:252`, `:289`, `:303-313`; `material_normal.fp:71-93` |
| `uInterpolationFactor` | MD3 frame blend | `gl_shader.cpp:259` |
| `tex`, `texture2`..`texture12` | diffuse (translated), layers, your textures | `gl_shader.cpp:329-366` |

### 7.4 What the shader cannot do

- **Move vertices.** Every material program uses `shaders/glsl/main.vp` (`gl_shader.cpp:721`); there is no
  vertex hook. No wobble, no normal extrusion, no wind, no squash in the shader. **WALL.** Missing piece: a
  user vertex-program hook in `FShader::Load` (`gl_shader.cpp:215-430`).
- **Read vertex colors.** The model vertex format has no color attribute
  (`src/common/rendering/hwrenderer/data/hw_modelvertexbuffer.cpp:46-53`). **WALL.**
- **Read the scene or depth.** No scene-color or depth sampler is bound for materials (sampler list,
  `gl_shader.cpp:329-342`). No refraction, heat haze or soft-particle fade. **WALL.**
- **Take a per-actor uniform.** See §7.5. **WALL.**

### 7.5 Per-actor data into a shader: the side channels (HACK)

There is no ZScript call that sets a material uniform. These reach the shader per actor anyway:

| Channel | Set from script | Shader sees | Side effect |
|---|---|---|---|
| Skin swap | `A_ChangeModel` skin | a different texture, so a different shader or `define` set | none; exact; depth-safe. **Best channel for discrete states** (tiers, damage stages, dissolve steps). |
| Alpha | `A_SetRenderStyle(a, STYLE_Translucent)`, `A_FadeOut` | `vColor.a` | translucent pass |
| Fill color | `SetShade(c)` + a `ColorIsFixed` style | `uObjectColor` (24-bit) | translucent pass; `getTexel` turns texels white, so sample `texture(tex, uv)` yourself |
| Transform | position, angles, `Scale`, `WorldOffset`, `SpriteRotation` | `ModelMatrix` | changes the look; scale can carry a small number if you divide it back out |
| Light | `LightLevel`, `bBRIGHT` | `vColor.rgb`, `uLightAttr` | changes shading |
| Translation | `Translation` | the diffuse texel colors | lossy on truecolor (§3) |

Not per actor, but scriptable: sector sprite colors (`Sector.SetSpecialColor`, `SetAdditiveColor`,
`wadsrc/static/zscript/mapdata.zs:545-546`) feed `uObjectColor`/`uAddColor` for every thing in that sector
(`hw_sprites.cpp:186-195`).

### 7.6 Two working shaders

**Rim / tier glow** (per eye, because `uCameraPos` is per eye):

```glsl
// shaders/rs/rim.fp
void SetupMaterial(inout Material mat)
{
    vec2 uv = vTexCoord.st;
    vec4 base = getTexel(uv);
    vec3 V = normalize(uCameraPos.xyz - pixelpos.xyz);
    float rim = pow(1.0 - max(dot(normalize(vWorldNormal.xyz), V), 0.0), RIM_POWER);
    rim *= 0.75 + 0.25 * sin(timer * 6.0);
    mat.Base   = vec4(mix(base.rgb, RIM_COLOR, rim), base.a);
    mat.Normal = ApplyNormalMap(uv);
    mat.Bright = vec4(vec3(rim), 1.0);       // rim pixels emissive
}
```

**Dissolve, driven by the actor's alpha** (style Translucent; the shader cancels the blend so survivors
stay opaque):

```glsl
// shaders/rs/dissolve.fp   (needs: texture RSNOISE "...", define EDGE_COLOR = "vec3(1.0,0.5,0.1)")
void SetupMaterial(inout Material mat)
{
    vec2 uv = vTexCoord.st;
    vec4 base = getTexel(uv);
    float progress = 1.0 - vColor.a;              // actor Alpha 1 -> 0
    float n = texture(RSNOISE, uv * 2.0).r;
    if (n < progress) discard;
    float edge = 1.0 - smoothstep(progress, progress + 0.06, n);
    mat.Base   = vec4(mix(base.rgb, EDGE_COLOR, edge), 1.0 / max(vColor.a, 0.004));
    mat.Normal = ApplyNormalMap(uv);
    mat.Bright = vec4(vec3(edge), 1.0);
}
```

Final alpha is `Base.a * vColor.a` (`main.fp:775`), so it comes out 1. For object-stable noise instead of
UV noise, use `(inverse(ModelMatrix) * vec4(pixelpos.xyz, 1.0)).xyz`.

**Quest cost: M.** One extra program bind per material change; per-pixel ALU in both eyes. Keep math short
and texture fetches few. Fallback when `gl_customshader` is off: the plain skin.

---

## 8. Dynamic lights on models (open question 9)

**Per-pixel light** happens when all of these hold: lights on, not fullbright, not a VOXELDEF voxel, no
`NoPerPixelLighting`, not the Shadow style, `gl_light_sprites` on (`hw_sprites.cpp:567-573`). Otherwise
the model gets one averaged color (`hw_sprites.cpp:177-184`). Lights are gathered within the actor's
`RenderRadius` by a BSP walk (`src/rendering/hwrenderer/scene/hw_spritelight.cpp:223-275`), always
attenuated by the surface normal (`hw_spritelight.cpp:266`). The `gl_light_models` CVAR is declared
(`hw_models.cpp:47`) and read nowhere.

**Global switch:** `gl_lights`, default **false** in source (`src/g_cvars.cpp:76`), checked once per frame
(`src/d_main.cpp:410-415`). The stock Quest launcher passes no cvar (`QuestZDoom:assets/commandline.txt:1`;
the profiles add only `--supersampling`, `--msaa` and `-iwad`), so `gl_lights` stays false unless the
player's config changes it. (Corrected 2026-12-08; see 16_RENDERING_WORLD, Conflicts item 2.) Build looks
that survive with lights off.

**Attaching lights.**

```
A_AttachLight('core', DynamicLight.PulseLight, 0xFF8020, 24, 40,
              DynamicLight.LF_DONTLIGHTSELF | DynamicLight.LF_ATTENUATE, (0,0,32), 0.5);
A_RemoveLight('core');
```

`A_AttachLight`, `A_AttachLightDef`, `A_RemoveLight` (`actor.zs:1336-1338`, natives
`src/playsim/a_dynlight.cpp:875-958`). Types: point, pulse, flicker, random flicker, sector, and color
pulse/flicker variants (`wadsrc/static/zscript/actors/shared/dynlights.zs:44-55`). Flags: subtractive,
additive, don't-light-self, attenuate, no-shadowmap, don't-light-actors, spot, don't-light-others,
don't-light-map (`dynlights.zs:32-43`). The offset rotates with the actor's yaw only
(`a_dynlight.cpp:387-392`). GLDEFS `object` / `frame` blocks attach lights per sprite frame
(`gldefs.cpp:974-1075`).

`LF_DONTLIGHTSELF` is the key flag for glowing cores: the light sits inside the model without
over-lighting it.

**Shadows from models: WALL.** The shadow map is 1D, built from level lines in an AABB tree
(`src/common/rendering/hwrenderer/data/hw_shadowmap.cpp:3`, `:31-54`). Actors are not in it. Missing piece:
an actor depth pass per light.

**Quest cost: M-L.** Per model per eye: a BSP walk on the CPU and a per-pixel loop over every touching
light on the GPU. One attached light per enemy across a room is expensive.

---

## 9. IQM skeletal animation, frames, interpolation (open question 6, 7)

### 9.1 Frame-driven models (MD3, MD2, IQM without decoupling)

Each sprite frame maps to a model frame (`FrameIndex`, `models.cpp:1031-1099`). Between states the engine
blends using the tic fraction (`models.cpp:367-406`), switchable by the player
(`gl_interpolate_model_frames`, `models.cpp:57`) or per model (`NoInterpolation`,
`InterpolateDoubledFrames`). Position is always interpolated (`hw_sprites.cpp:829`). **Angles only
interpolate with `+INTERPOLATEANGLES`** (`models.cpp:89-92`; flag `src/scripting/thingdef_data.cpp:377`);
without it a turning model steps at 35 Hz, which is obvious at 72-90 Hz in a headset.

### 9.2 Decoupled IQM animation (4.12 API)

Needs `+DECOUPLEDANIMATIONS` (`thingdef_data.cpp:354`) and a MODELDEF `BaseFrame`
(`p_actionfunctions.cpp:5198-5206`). Then:

```
SetAnimation('Run', framerate: -1, flags: SAF_LOOP);      // -1 = the IQM's own rate
SetAnimation('Hit', 30, interpolateTics: 3);              // blend over 3 tics
SetAnimationFrameRate(0);                                 // freeze in place (hit-stop)
SetAnimationFrameRate(30);                                // resume
```

`actor.zs:1340-1373`; flags `SAF_INSTANT/LOOP/NOOVERRIDE` (`wadsrc/static/zscript/constants.zs:381-386`).
Clip lookup by name, rate from the file when -1, start/loop/end frames
(`p_actionfunctions.cpp:5250-5326`). Blends between clips with a 4-way interpolation
(`models.cpp:355-366`; `p_actionfunctions.cpp:5265-5291`). A rate of 0 holds the current pose: the call
re-anchors the start frame to the current frame (`p_actionfunctions.cpp:5382-5387`) and a zero rate
returns it (`models.cpp:291`). `SetAnimationUI` variants exist for ui scope (`actor.zs:1341`). A separate
animation file per slot: MODELDEF `Animation n` (`models.cpp:822-841`) or `A_ChangeModel`'s animation
arguments.

### 9.3 Attachments on model 0's skeleton

With `ModelsAreAttachments` (or decoupled animation), every slot after 0 is skinned with model 0's bone
matrices (`models.cpp:593-607`; `constants.zs:1552`). A helmet, an outline shell or a glowing armor layer
exported with the same joints follows every animation for free.

### 9.4 No bone access from ZScript: WALL

Searching `wadsrc/static/zscript` for "bone" finds only Heretic/Hexen names (`knight.zs:21-22`,
`dsparil.zs:282`, `korax.zs:95-207`) and the flag comment (`constants.zs:1552`). Bone matrices live only
inside the draw (`models.cpp:542-579`). No look-at heads, no IK, no ragdoll, no "spawn sparks at the left
hand". Missing piece: a ZScript `GetBoneTransform` plus a play-side bone evaluation.

**HACK that gets the hand position anyway:** bake bone positions per frame offline into a ZScript constant
table, then compute the current frame in ZScript with the engine's own formula: frame = (tic - startTic) /
35 x framerate, wrapped on loop (`models.cpp:289-307`). You know `startTic`, rate and clip because you set
them. Cost M to build, S at runtime.

**Quest cost: M.** Bones are recomputed on the CPU in every draw (`models.cpp:567-575`;
`models_iqm.cpp:588-608` caches nothing), so per eye, and uploaded per draw (`models.cpp:605`). With a
uniform-buffer bone store, one upload holds at most one uniform block
(`src/common/rendering/hwrenderer/data/hw_bonebuffer.cpp:47-49`). Joint count is the knob.

---

## 10. Model flags

MODELDEF keywords (`models.cpp:884-962`, `:1100-1118`) and their constants (`constants.zs:1536-1554`).
Runtime override per actor: `SetModelFlag`, `ClearModelFlag`, `ResetModelFlags` (`actor.zs:1346-1348`,
natives `p_actionfunctions.cpp:5400-5424`); applied over every frame of the actor (`models.cpp:1246-1249`).

| Flag | Look use |
|---|---|
| `IgnoreTranslation` | keep a mesh out of the actor's palette swap (frame-wide, all slots) |
| `PitchFromMomentum`, `UseActorPitch`, `UseActorRoll`, `InheritActorPitch/Roll` | missiles and fliers bank and nose over (`models.cpp:95-138`) |
| `Rotating` + `rotation-speed/-vector/-center` | pickup spin on real time, smooth at any refresh (`models.cpp:116-128`, `:177-182`) |
| `DontCullBackfaces` / `ForceCullBackfaces` | culling control (`hw_models.cpp:66-69`); force-cull is what makes an inverted-hull shell work |
| `NoPerPixelLighting` | cheaper lighting |
| `ModelsAreAttachments` | slots 1+ use model 0's bones |
| `UseRotationCenter`, `CorrectPixelStretch` | pivot and aspect fixes (`models.cpp:149-171`) |
| `NoInterpolation`, `InterpolateDoubledFrames` | frame blending control |

A negative scale product flips culling (`models.cpp:201-203`, `hw_models.cpp:68`).

---

## 11. Canvas and camera textures as skins

**Canvas (ZScript-drawn).** Declare in ANIMDEFS: `canvastexture RSCANV01 256 256`
(`src/gamedata/textures/animations.cpp:335-338`, `:710-760`; short names only, `:727`). Get it with
`TexMan.GetCanvas("RSCANV01")` (`wadsrc/static/zscript/engine/base.zs:325`) and draw with the `Canvas`
class: textures, shapes, text, lines, fills, clip rects (`base.zs:522-551`). Use it as a skin by name
(`model.cpp:122-124`). The engine renders a canvas only when it was drawn to or bound
(`hw_entrypoint.cpp:377-388`; binding sets the flag, `gl_renderstate.cpp:336`) and does not clear it
(`gl_framebuffer.cpp:262-276`), so marks persist. Uses: a boss whose wounds you paint, a robot face screen,
a score display on a cabinet, a per-boss "heat" map. Every actor using the canvas shows the same image, so
keep a small pool per boss.

**Unverified on Quest** (corrected 2026-12-08; see 19_HUD_UI §10). The API exists, but in VR the canvas
pass sets no viewport or 2D projection of its own (`src/common/rendering/hwrenderer/hw_draw2d.cpp:66-72`)
and `Canvas.Dim` is dropped (`hw_draw2d.cpp:125-132`), so by code reading the drawing may land at the
wrong size or place. Test on the device before building on a canvas skin.

**Camera texture.** `TexMan.SetCameraToTexture(viewpoint, "RSCAM01", fov)`
(`wadsrc/static/zscript/doombase.zs:30`). A mirror visor or a TV-head monster. Each one is a full extra
scene render (`hw_entrypoint.cpp:392-410` (`canvasTextureInfo.UpdateAll` at `:395`)).

**Quest cost:** canvas S-M (one offscreen pass when changed); camera L.

---

## 12. Post-process shaders (open question 8)

**Declare in GLDEFS** (`gldefs.cpp:1514-1764`):

```
HardwareShader PostProcess scene
{
    Name    "RSHitVignette"
    Shader  "shaders/pp/rs_vignette.fp" 330
    Uniform float uAmount
    Uniform vec3  uTint
    Texture RSDIRT "textures/rs/dirt.png"
}
```

```glsl
// shaders/pp/rs_vignette.fp   (InputTexture, TexCoord, FragColor are provided)
void main()
{
    vec4 c = texture(InputTexture, TexCoord);
    float v = smoothstep(0.25, 0.75, length(TexCoord - vec2(0.5))) * uAmount;
    FragColor = vec4(mix(c.rgb, uTint, v), c.a);
}
```

Targets: `beforebloom`, `scene`, `screen` (`gldefs.cpp:1526-1530`). Uniform types int/float/vec2-4, with a
default value or bound to a CVAR (`gldefs.cpp:1551-1742`). The prolog gives `InputTexture`, your textures,
`TexCoord` and `FragColor` (`hw_postprocess.cpp:957-987`). On mobile builds the program is compiled as
`#version 310 es` whatever number you write (`src/common/rendering/gl/gl_shaderprogram.cpp:269-270`), so
write GLSL ES-safe code.

**From ZScript:** `PPShader.SetEnabled(name, bool)` and `PPShader.SetUniform1f/2f/3f/4f/1i`
(`wadsrc/static/zscript/engine/ppshader.zs:1-9`). They are `clearscope`, so a ui `RenderOverlay` can feed a
smooth per-frame value. There is no built-in timer uniform; pass your own.

**In VR:** `beforebloom` and `scene` run inside the per-eye loop (`hw_entrypoint.cpp:145-208`, `:198`;
`hw_postprocess.cpp:1132-1146`). `screen` runs only from `CopyToBackbuffer` (`gl_postprocess.cpp:168`),
which the VR flush never calls when there are two eyes (`gl_postprocess.cpp:116-161`). **Use `scene`.**

**Walls.** No scene depth and no eye index reach the shader (prolog, `hw_postprocess.cpp:957-987`). No
world-space fog volumes, outlines from depth, or effects that must differ per eye. Effects are centered on
each eye's texture, which is fine for vignettes and color grades.

**Quest cost: M** per enabled shader: one full-screen pass per eye. Player switch `gl_custompost`.

---

## 13. Particles, VisualThinkers and sprite effects around models (open question 11)

- `A_SpawnParticle`, `A_SpawnParticleEx` with texture, style, roll (`actor.zs:1225-1226`).
- `Level.SpawnParticle(FSpawnParticleParams)` (`doombase.zs:382-403`, `:560`). Flags in
  `constants.zs:716-733`: `SPF_FULLBRIGHT`, `SPF_RELATIVE`, `SPF_ROLL`, `SPF_REPLACE`, `SPF_NOTIMEFREEZE`,
  `SPF_FACECAMERA`, `SPF_STRETCHPIXELS`, and **`SPF_ALLOWSHADERS`**, which lets a textured particle run its
  texture's material shader (`hw_sprites.cpp:1455`). Your hologram shader works on sparks too.
  (Corrected 2026-12-08; see 17_PARTICLES_FX, Conflicts items 1-2.) The `REL` flags such as `SPF_RELATIVE`
  are read only by `A_SpawnParticle` and `A_SpawnParticleEx` (`p_actionfunctions.cpp:1677-1700`,
  `:1738-1761`); `Level.SpawnParticle` ignores them (`vmthunks_actors.cpp:2280-2287`). With the fork's
  default `gl_billboard_faces_camera` true, `SPF_FACECAMERA` and `SPF_NOFACECAMERA` change nothing
  (`hw_sprites.cpp:93`, `:415-418`).
- `VisualThinker` (`wadsrc/static/zscript/visualthinker.zs:1-90`): a scriptable sprite with no actor
  overhead: position, velocity, scale, offset, roll, alpha, texture, translation, render style, light level,
  flip flags, and particle mode. Spawn with `VisualThinker.Spawn(...)` or `Level.SpawnVisualThinker`
  (`doombase.zs:561`). Two limits (corrected 2026-12-08; see 17_PARTICLES_FX, Conflicts item 3): it is
  always drawn in the translucent list whatever its style (`hw_sprites.cpp:1704`), and it cannot be a
  flat or wall sprite (`hw_sprites.cpp:376`, `:1461`).
- Particle cap: `r_maxparticles` 4000 by default (`g_cvars.cpp:125`).
- **Models never get the engine's sprite shadow** (`hw_sprites.cpp:953-957`). A blob shadow is a
  `+FLATSPRITE` actor under the model; a VisualThinker cannot lie flat (corrected 2026-12-08; see
  17_PARTICLES_FX, Conflicts item 3).

**Quest cost: S** per particle, **M** as counts grow (each is a quad in both eyes, translucent).

---

## 14. Decals on models: WALL

Decals are stored on a wall side (`src/playsim/a_sharedglobal.h:53`, `side_t *Side`) and drawn by the wall
code (`src/rendering/hwrenderer/scene/hw_decal.cpp:200`, `:440`). `A_SprayDecal` (`actor.zs:1315`) only finds
walls. Missing piece: a decal projected onto model triangles.

Stock substitutes: damage-stage skins or surface skins (§2), a canvas skin you paint (§11), or a small
flat/wall sprite actor stuck to a rigid part (it cannot follow bones, §9.4).

---

## 15. Cheap per-actor knobs

| Knob | What it does | Citation |
|---|---|---|
| `LightLevel` (+ `+ADDLIGHTLEVEL`) | overrides or adds to the sector light for this actor: brightness pulses with no dynamic light | `actor.h:1216`; `src/playsim/actorinlines.h:197-208`; flag `thingdef_data.cpp:347` |
| `bBRIGHT` | full light, skips per-pixel lights | `hw_sprites.cpp:1219-1222`, `:567` |
| `WorldOffset` | render-only offset: shake a model on hit without moving it | `actor.zs:102`; `hw_sprites.cpp:936-938` |
| `SpriteRotation` | extra yaw for models | `models.cpp:147` |
| `Scale` | live squash and stretch | `models.cpp:82-84` |
| `bInvisibleInMirrors` / `bOnlyVisibleInMirrors` | mirror-only ghosts | `hw_sprites.cpp:838-847` |

`Scale` and `WorldOffset` are read raw each frame, not interpolated, so changes step at 35 Hz.

---

## 16. Arcade tricks this allows

Each trick names the exact pieces. Verdicts as in §0.

### 16.1 Inverted-hull outline (cel outline): BUILDABLE, cost S

1. Offline tool (code, not Blender): copy the mesh, push every vertex out along its normal by a fixed
   amount, flip triangle winding. Keep the IQM joints and weights identical.
2. MODELDEF: body in slot 0, shell in slot 1 with a flat outline skin; `ForceCullBackfaces` before the
   frames (`hw_models.cpp:66-69`); `ModelsAreAttachments` so the shell rides the body's bones
   (`models.cpp:593-607`).
3. Shell skin: solid color plus an all-white brightmap so the line ignores sector light (`main.fp:756`).
4. Runtime: color by skin swap on slot 1 (not by translation: that would band the body too, fact 1);
   on/off with `CMDL_HIDEMODEL`.

```
Model RSDrone
{
    Path "models/rs/drone"
    Model 0 "drone.iqm"
    Skin  0 "drone.png"
    Model 1 "drone_shell.iqm"
    Skin  1 "outline_black.png"
    ForceCullBackfaces
    ModelsAreAttachments
    FrameIndex DRON A 0 0
}
```

The shell stays in the opaque pass with depth writes, so it is correct in both eyes. Its thickness is in
world units, which is what you want in VR. Without IQM, for MD3, add the shell with `generatorindex 0`
(§2).

### 16.2 Hit flash: three recipes

| Recipe | How | Depth-correct | Cost |
|---|---|---|---|
| A. White skin | `bBRIGHT = true` + `A_ChangeModel` to an all-white skin for 2 tics, then back | yes | S; precache the white skin (§2) |
| B. Stencil | `SetShade("FFFFFF"); A_SetRenderStyle(1, STYLE_Stencil); bBRIGHT = true;` for 2 tics (`main.fp:194-196`) | no (translucent pass) | S, zero assets |
| C. Translation | a TRNSLATE "all white" table | yes | lossy on truecolor, first-use hitch (§3) |

Add `WorldOffset` jitter for 3 tics and `SetAnimationFrameRate(0)` for 2-4 tics (§9.2) for hit-stop.

### 16.3 Tier aura / rarity glow: BUILDABLE, cost S-M

- Body: tier skin variant with the rim shader (§7.6), `define RIM_COLOR` per tier. Swap the skin to change
  tier.
- Extra light with lights on: `A_AttachLight(..., LF_DONTLIGHTSELF)` (§8).
- Orbiting sparks: `SpawnParticle` with `SPF_RELATIVE | SPF_FULLBRIGHT`, or VisualThinkers (§13).
- Ground ring: an additive `+FLATSPRITE` follower or VisualThinker.
- An additive aura **shell** needs a second actor, because style is per actor (fact 1). On the same actor
  use a dithered shell instead: discard a screen-door pattern in the shell's shader and keep it opaque (the
  engine's `DITHERTRANS` block, `main.fp:939-958`, is a template).

### 16.4 Palette-swap enemy tiers (NES/arcade style): EXISTS, cost S

Indexed skins in the game palette, or voxels, plus one TRNSLATE entry per tier (§3). For voxels, the
16x16 palette skin swap gives full color with no palette limit (§4). Ideal for ROM-accurate color
variants.

### 16.5 Dissolve death: BUILDABLE, cost M

Death state: swap to the dissolve skin (§7.6), `A_SetRenderStyle(1, STYLE_Translucent)`, then
`A_FadeOut(0.03)` each tic. The shader turns alpha into dissolve progress. Stepped alternative with depth
writes: 8 skins with `define STEP=n`, swapped per tic (8 programs at startup).

### 16.6 Hologram / spawn-in scan: BUILDABLE, cost M

`STYLE_Add` (brightmaps stay on, `hw_sprites.cpp:119`) + a shader that draws scan bands from
`pixelpos.y` and `timer`, a rim from `uCameraPos`, and color from `grayscale(base)`. Zero-shader fallback:
`STYLE_AddShaded` + `SetShade` (luminance-as-alpha in one color, `main.fp:205-210`). Spawn-in scan: a skin
step sequence with `define CUT=n` that discards above a model-space height, using `inverse(ModelMatrix)`.

### 16.7 Energy weapons: BUILDABLE, cost S-M

- Beam: a long thin model actor, `Scale.Y` set to the length, `STYLE_Add`, scrolling UV shader on
  `timer`, `UseActorPitch` (§10).
- Charge glow on the held gun: `A_OverlayRenderStyle` / `A_OverlayTranslation` on the weapon layer, or
  `A_ChangeModel` from the weapon state to a hotter skin (§2, §5.4).
- Muzzle and impact: textured particles with `SPF_ALLOWSHADERS`, a short attached light.

### 16.8 Freeze / petrify: EXISTS, cost S

`SetAnimationFrameRate(0)` (§9.2) + a gray TRNSLATE (`%[...]` desaturation) or an ice skin with a
glossy rim shader.

### 16.9 Damage stages and boss wounds: EXISTS, cost S

Surface skins per body part (`CMDL_USESURFACESKIN`), with no whole-model skin set (§2). For painted
wounds, a canvas skin pool (§11).

### 16.10 Pickup spin, bob and glow: EXISTS, cost S

`Rotating` (real-time, smooth), `+FLOATBOB`, brightmap, a small attached light.

---

## 17. The walls (what needs REMA)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Vertex shaders (wobble, extrude, wind, squash) | no user vertex program; all materials use `main.vp` (`gl_shader.cpp:721`) | baked MD3 frames; IQM bones; pre-inflated meshes |
| Per-actor shader uniforms | no `uniform` in material blocks (`gldefs.cpp:1311-1421`); no ZScript setter | skin swaps with `define`s; alpha; fill color; `ModelMatrix` (§7.5) |
| Exact truecolor recolor / tint per actor | translation goes through the 8-bit path (`image.cpp:205-212`); no per-actor tint uniform in the Normal style | indexed skins; pre-made tinted skins; voxel palette skins |
| Bone read/write, IK, look-at, ragdoll | no ZScript bone API (§9.4) | offline bone tables + frame math in ZScript |
| Decals on models | decals belong to `side_t` (`a_sharedglobal.h:53`) | damage skins; canvas skins |
| Translucent models with depth / correct sorting | translucent pass never writes depth (`hw_drawinfo.cpp:603`) | dithered discard in the opaque pass |
| Mixed styles on one actor (opaque body + additive shell) | one style per actor (`hw_sprites.cpp:1231`) | second follower actor; dithered shell |
| Refraction, heat haze, soft particles | no scene color or depth sampler in materials (`gl_shader.cpp:329-342`) or post-process (`hw_postprocess.cpp:957-987`) | additive rims; post-process color effects |
| Models casting shadows | 1D line shadow map only (`hw_shadowmap.cpp:3`, `:31-54`) | blob shadow sprites |
| Screen-space outline from depth/normals | post-process has no depth (`hw_postprocess.cpp:957-987`) | inverted hull (§16.1) |
| Vertex colors | not in the model vertex format (`hw_modelvertexbuffer.cpp:46-53`) | bake into the skin |
| Fuzz shader on models | override dropped for models (`hw_models.cpp:130`) | write a fuzz material shader on a fuzz skin |
| Per-eye post-process data | no eye index uniform; `screen` target skipped in VR (`gl_postprocess.cpp:116-161`) | `scene` target with symmetric effects |
| Bones computed once per frame | computed per draw, per eye (`models.cpp:567-575`) | fewer joints; fewer skeletal actors |

---

## 18. Quest cost cheat sheet (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Extra mesh slot | one more draw per surface per eye | S |
| Skin swap | texture bind; first use loads the file | S (precache it) |
| New translation pair | CPU decode + palette match + upload on first draw; a texture copy in memory | M once |
| Non-Normal style | translucent sorted pass, no depth, overdraw x2 eyes | M |
| Material shader | program switch + per-pixel ALU x2 eyes; compile at boot per define set | M |
| Dynamic light on a model | CPU BSP walk + GPU per-pixel loop, per eye | M-L |
| IQM skeleton | CPU bone math per draw per eye | M, scales with joints |
| Canvas skin | offscreen pass when changed or bound; unverified on Quest (§11) | S-M |
| Distance cull | `gl_sprite_distance_cull` (default 2000) drops models past it before any cost (`hw_sprites.cpp:763`, `:786-787`); added 2026-12-08, see 16_RENDERING_WORLD Conflicts item 3 | saves |
| Camera skin | full extra scene render | L |
| Post-process shader | full-screen pass per eye | M each |
| Particles / VisualThinkers | translucent quads, x2 eyes | S each, M in crowds |

## 19. Check on the device before committing

1. `gl_lights`, `gl_customshader`, `gl_custompost`, `vid_preferbackend` values in a fresh QuestZDoom
   install (source defaults: off, on, on, 0).
2. Subtract on a model (§5.1, code reading says it works).
3. A 16x16 skin override on a VOXELDEF voxel (§4).
4. A post-process shader compiling under `#version 310 es` on the headset (§12).
5. The first-use hitch of a translated 1024x1024 skin, to decide recipe A vs C for hit flashes (§16.2).
