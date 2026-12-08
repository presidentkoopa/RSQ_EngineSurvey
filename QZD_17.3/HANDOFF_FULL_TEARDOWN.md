# Hand-off: make the QuestZDoom 17.3 teardown a complete engine reference

**Repo:** `presidentkoopa/RS_EngineSurvey`, folder `QZD_17.3/` (public repo). Work on `main`.
**Owner:** PresidentKoopa. Written 2026-12-07.

## Why

The teardown is trusted because every claim is cited to `path:line` in the engine source. But it only covers
the topics it was asked in October (hands, melee, vehicles, mechs, flight, grapples, grab, shields, bows,
movement, time, HUD layers). It reads like a full reference and it is not one. On 2026-12-07 a question about
model looks (skins, recolours, shaders, glow) got nothing from it: the answer had to come from the engine
source directly. The owner wants it to be **the** reference: any question about what a mod can do on stock
QZD 17.3 should be answerable from this folder.

## The engine

- emawind84's QuestZDoom PC edition, tag **`qzd17.3`** of `https://github.com/emawind84/gzdoom`.
- Its `wadsrc/static/zscript.txt` says `version "4.14.2"`: it is a **GZDoom 4.14.2** base plus the VR layer.
  Every GZDoom 4.x mod feature is in scope, not only the VR parts.
- Mods only: ZScript, DECORATE, ACS, MODELDEF, GLDEFS, TEXTURES, SNDINFO, MAPINFO, MENUDEF, CVARINFO, KEYCONF,
  LANGUAGE, SBARINFO, VOXELDEF, DECALDEF, TERRAIN, etc. No engine changes are possible for this target.
- Clone it blobless and sparse; the full repo is large:
  `git clone --filter=blob:none --sparse -b qzd17.3 https://github.com/emawind84/gzdoom qzd`

## What exists now (read it first, keep its style)

- `QZD_17.3/README.md` is the index. `surveys/_BASELINE_FACTS.md` is ground truth for the VR surface.
- `surveys/00_CAPABILITIES.md`, sections 0 to 8: the VR hand poses, VR data, the sprite layer and hand models,
  tracing, time, camera, "Rendering a mod can use" (a short section), and gotchas.
- `surveys/01`-`11` (topic reports), `99_OVERLOOKED.md`, the melee deep dive and its corrections file.
- `apply/`: build notes for specific RSQ mods.
- **In progress (being written 2026-12-07):** `surveys/12_MODEL_LOOKS.md` covers models, skins, translations,
  render styles, material and post-process shaders, lights on models and IQM animation. If it exists when you
  start, review it and keep it. Don't redo it.

Style to keep: plain sentences, a go/no-go table at the top of each report, every claim cited to `path:line`
at tag `qzd17.3`, a minimal working example for each feature, the Quest standalone cost, and a clear line
where stock QZD stops ("needs REMA").

## The job

### Step 1. The gap map (do this first, commit it alone)

Go through the engine **area by area** and write `QZD_17.3/COVERAGE.md`: one table, each area marked
**covered** (which file and section), **partly** (what is missing), or **missing**. At least these areas:

| Area | Look at (start points, not limits) |
|---|---|
| Actors: flags, properties, states, the thinker list, iterators, BlockThingsIterator, LineTracer | `wadsrc/static/zscript/actors/`, `src/playsim/` |
| ZScript language and VM limits: version ceiling, structs, dynamic arrays, maps, function pointers, serialization, `ui`/`play`/`clearscope` | `src/common/scripting/` |
| Events: every EventHandler/StaticEventHandler hook, netevents, ordering | `wadsrc/static/zscript/events.zs`, `src/events.cpp` |
| Rendering a mod can drive: models, voxels, sprites, render styles, translations, dynamic lights, GLDEFS (lights, brightmaps, glow, materials, hardware shaders, skyboxes), post-process shaders, camera textures, portals, fog, sector colours | `src/r_data/`, `src/rendering/`, `src/common/rendering/`, `wadsrc/static/shaders/` |
| Particles and visual effects: A_SpawnParticle(Ex), FSpawnParticleParams, VisualThinker (if in 4.14), decals, trails | |
| Sound and music: SNDINFO, ambient, sound properties, A_StartSound flags, ZMusic | `src/sound/`, `src/common/audio/` |
| HUD and UI: SBARINFO, ZScript status bars, StatusBarCore, Screen drawing, fonts, menus (MENUDEF and ZScript), option menus in VR | `wadsrc/static/zscript/ui/` |
| Maps and level features: UDMF, ACS specials, line/sector specials, 3D floors, slopes, polyobjects, MAPINFO, terrain | `src/maploader/`, `src/playsim/p_*.cpp` |
| Input: KEYCONF, aliases, buttons in the ticcmd, VR controller mapping | |
| Netplay and sync rules for mods: what runs where, consoleplayer pitfalls, netevents, `ui` vs `play` | |
| Save games: what serializes, what breaks old saves | |
| CVars: CVARINFO, user vs server, archive, reading them in play code | |
| Performance on Quest standalone: what costs what (actors, lights, models, shaders, traces) | |
| Physics and movement: friction, gravity, velocity, collision, z-movement | |
| The VR layer (re-check `_BASELINE_FACTS.md` is still complete and correct) | `src/common/rendering/gl/` VR files, `hw_vrmodes`, OpenXR/OpenVR |

### Step 2. Fill the gaps, one report per area

For each **missing** or **partly** area, write `surveys/NN_<AREA>.md` (numbering on from the last file) in
the house style. Each report: a go/no-go table; the full surface (every native function, property and lump
keyword that area exposes, with its `path:line`); a minimal working example per feature; the Quest cost;
the gotchas; and what needs REMA. Update `COVERAGE.md` and the `README.md` index in the same commit.
One area per commit.

### Step 3. Verify

For every report, a second pass by someone who did not write it: pick 20 random citations and open them at
the tag. A wrong or missing citation gets fixed, and the corrections go in `verification/<NN>_corrections.log`,
as the Helion folder does. Where a claim is about behaviour rather than an API (for example "translations
recolour truecolour model skins"), say how it was proven: source reading, or a test run (the owner's Linux
rig is REMA, not QZD, so a REMA test proves nothing about QZD on its own; say so when you use it).

## Rules

- Read-only on every repo except `RS_EngineSurvey`. Do not touch the owner's other mods.
- Never quote engine source at length: cite `path:line` and describe it. The repo is public.
- No guessing. If the source doesn't settle a question, write "not settled" and what would settle it.
- Plain short sentences. The owner reads these to make design calls.
- Commit by explicit path, small commits, message names the area. Push to `main`.
- When done: `COVERAGE.md` shows every area **covered**, and the README index lists every report.
