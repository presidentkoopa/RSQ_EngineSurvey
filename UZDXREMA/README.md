# REMA engine survey

**Engine read:** `main` at `1f598f452a` (2026-12-16). **Compared with:** UZDoom `5.0.0` (`292cf42`), and DoomXR
`28e693e` where it matters what was inherited.
**Started:** 2026-12-21, on the owner's word. **No engine code is changed by this survey.**

**What this is.** The same kind of teardown as the QuestZDoom one, for the engine you own. It goes through REMA piece by
piece and says, for each piece: what it is, whether it is on, and whether it should stay. The aim is a clean engine.

**Engine only.** The games are not read. If a cut breaks something a game needs, that gets fixed in the game's repo later.

Every claim points at `path:line` in this commit. Comments, READMEs and old notes are leads, never evidence.
Nothing is removed on the strength of a report. The cut list comes last, and the owner approves it item by item.

## The reports

| # | Report | Covers | Status |
|---|---|---|---|
| 01 | `01_VR_RUNTIME.md` | Headset, controllers, tracking, stereo, menus and HUD in VR | **written and checked** |
| 02 | `02_BODY.md` | The body: rig, IK, inference, trackers, neck, height | **written and checked** |
| 03 | `03_HANDS.md` | Hands, fingers, grips, gun fit, Posebench, two-hand holds | **written and checked** |
| 04 | `04_HOLSTERS_GRAB_GUARD.md` | Holsters and gear, grabbing, the VR toolkit, shields | **written and checked** |
| 05 | `05_NETPLAY.md` | How REMA netplay works, end to end | **written and checked** |
| 06 | `06_NETPLAY_SAFETY.md` | Everything that could put two machines out of step | **written and checked** |
| 07 | `07_AVATAR_CONTRACT.md` | Every engine hook RS_Avatar stands on | **written and checked** |
| 08 | `08_RADIANCE.md` | RS_Radiance explained, and what it costs the engine | **written and checked** |
| 09 | `09_ONE_GAME_CODE.md` | Engine code that was only ever for one game | **written and checked** |
| 10 | `10_EFFECTS.md` | Smoke, particles, debris, wall damage, fire volumes, effect lights, eyes and ears, knock-back | **written and checked** |
| 11 | `11_WORLD_DRAWING.md` | Beams, lines, cones, floating panels, marks, scope camera, finishing passes, what each adds to the main program | **written and checked** |
| 12 | `12_RENDERER.md` | Drawing paths, both eyes in one pass, distance limits, the main drawing program, lights, loading, performance tools | **written and checked** |
| 13 | `13_SIM_LANE.md` | Every `sim_` switch: what it does, what it gained, whether a netgame needs it. The job system. What to keep of `tools/sim_lane` | **written and checked** |
| 14 | `14_CONTENT.md` | Model formats, textures, sound, map loading, questions a script can ask about a model | **written and checked** |
| 15 | `15_SURFACE.md` | Every new setting and script function with its report, the menus, the keys a new player gets | **written and checked** |
| 16 | `16_STOCK_DOOM.md` | What changed in Doom itself, what an ordinary mod or map would notice, and the new things Doom can do | **written and checked** |
| | **`FIX_LIST.md`** | What to fix first, in plain words | started |
| | **`CUT_LIST.md`** | What could go. The owner says yes line by line | started, wave 2 adds to it |
| S1 | `S1_TEXTURELIGHTS_AND_GLOW.md` | Side report: two UBQ mods, how they would live on REMA, and what the engine could shed if GlowInTheDark is the glow | **written** |

`checks/` holds the second reader's notes for each report: 20 citations drawn at random, and every claim he overturned.

## The words used

**Verdict** (a proposal, never a decision):

| Word | Meaning |
|---|---|
| **CORE** | RS_Avatar or netplay stops working without it |
| **KEEP** | Ordinary Doom mods rely on it, or it is worth having for every player |
| **MOVE OUT** | It works, but it was only ever for one game. It does not belong in a clean engine |
| **CUT?** | Two separate pieces of evidence say nothing uses it |
| **UNKNOWN** | The source does not settle it. The report says what would |

**Netplay class:**

| Word | Meaning |
|---|---|
| **SYNCED** | Game state. Every machine works out the same value |
| **COMMAND** | Travels between players inside the tic command or a net message |
| **LOCAL** | This machine only: drawing, sound, feel. Game logic must never read it |
| **RISK** | A value that can differ between machines reaches game logic. The report shows the path |

## What protects a part

From the owner, 2026-12-21: "netplay and avatar are critical systems", and "if we break something they need we will fix
it later in their repos. i want a clean engine". And the yardstick: "i want to keep it and make it the best doomvr engine it can be for
netplay". On sweeps: "sweeps went out of control, yea".

| | |
|---|---|
| RS_Avatar and netplay | What they need is CORE |
| Ordinary Doom mods still running | What they need is KEEP |
| RS_Radiance | Stays, and gets explained (report 08) |
| A game needing it | Not a reason to keep it |

## The size of it

Counted 2026-12-21 with `git diff --no-index` between the two source trees.

| | |
|---|---|
| Lines added over UZDoom 5.0.0 | 262,784 in 884 files (`src` 209,763; `wadsrc` 53,021) |
| The same count on 2026-12-07 | 219,257 in 741 files |
| New settings | 777. DoomXR already had 101 of them |
| New script functions | 715 |
| ...with no caller found in the engine's own scripts, RS_Avatar, RS_Radiance or RS_Ballistics | 370 (365 in the first count) |

**Report 15 went through all 370: they are spare parts, on the cut list already, or waiting for a mod.** The search is by name, so it can be wrong in both directions.

## The tables

`data/` holds the raw lists every report started from. They are search results, not findings.

| File | One row per |
|---|---|
| `data/functions_by_report.tsv` | **Every new script function**: its report, who calls it, and what an unused one is for. Replaces `functions.tsv` |
| `data/settings_by_report.tsv` | **Every new setting**: its report, saved or not, shared or not, in a menu or not |
| `data/functions.tsv` | The first count of script functions. Six are missing from it |
| `data/settings.tsv` | New setting: default, flags, whether DoomXR had it, who names it |
| `data/files.tsv` | Changed or added file, with line counts |
| `data/markers.tsv` | `[BRACKET]` feature marker in the added code |
| `data/left_to_read.tsv` | Changed or added file, sorted under the report that should cover it |

**All sixteen are written and checked** (2026-12-21). What came out of them is in `FIX_LIST.md` and `CUT_LIST.md`.
