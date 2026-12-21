# Check of 08_RADIANCE.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `8108`, 20 of 178 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 139 | `mapdata.zs:696-735` | The floor glow calls | OK |
| 2 | 395 | `gitd_handler.zs:561-577` | Glow picks at random the safe way | OK |
| 3 | 377 | `hw_drawinfo.cpp:3854-3857` | Same for the whole scene, by its own words | OK |
| 4 | 153 | `gitd_presets.zs:249-251` | Veins are on in the first preset | OK |
| 5 | 214 | `hw_postprocess.cpp:1693` | Bloom off returns at once | OK |
| 6 | 473 | `rss_effects.zs:299-307` | `OnSweepCrossed` needs RS_Main | OK |
| 7 | 260 | `hw_renderstate.h:246-268` | 64 bytes of second colours | OK |
| 8 | 453 | `rss_effects.zs:663-700` | Two effects write one number | OK |
| 9 | 141 | `main.fp:4234-4337` | Floor glow on the card | OK |
| 10 | 257 | `hw_renderstate.h:216-388` | 2,000 bytes a draw | OK |
| 11 | 222 | `hw_postprocess.cpp:90-160` | The flashlight cone pass | OK |
| 12 | 227 | `a_dynlight.cpp:1203-1204` | His light follows his own hands | OK |
| 13 | 208 | `hw_postprocess_cvars.cpp:37-107` | Bloom settings are saved | OK |
| 14 | 173 | `hw_drawinfo.cpp:1868-1927` | The search for lights in the fog | OK |
| 15 | 261 | `hw_renderstate.h:355-387` | 64 bytes of outlines | OK |
| 16 | 313 | `cvarinfo:785` | `rss_fx_tier` | OK |
| 17 | 263 | `vk_renderdevice.cpp:759` | The count starts again at frame end | OK |
| 18 | 264 | `main.fp:5024` | One of the "is this off?" tests | OK |
| 19 | 373 | `docs/FEATURES.md:218-224` | The rule against growing the note | OK |
| 20 | 264 | `main.fp:4347` | One of the "is this off?" tests | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words, co-op | Random Look and the two New Look switches break co-op | In plain Doom mostly harmless. With some mods it can split the game. Still leave them alone |
| 12.2 | After it, every dice throw differs: "damage, monster choices, all of it" | Only dice **without a name**, thrown outside a thing's own turn: event handlers, and guns fired by a player |
| 12.2 | - | Added: a death during a monster's turn also uses up that one thing's dice for the rest of the turn |
| 12.2 | - | Added: the check does not watch these dice, so the message comes late |
| Too many knobs | About 430 menu rows | About 410 (counted: 409, on 38 pages) |
| The stall row | 300 blocks | 300, of which 298 can be used (`vk_buffer.cpp:131-140`). The 9,500 and 50,600 stay right |

**Random Look does use the shared, unnamed dice** (`rsr_looks`, `random(1, ...)`; `codegen.cpp:8561`, `m_random.cpp:103`). It rolls on one PC only.

## What I tried to break and could not

- **2,000 bytes a draw against 384 in stock.** Added up both structs by hand. Right. The parts add up too: 1,072 + 416 + 64 + 64 = 1,616 extra.
- **The engine pays this with Radiance off.** The note is one fixed size, copied whole for every draw. Nothing makes it smaller when an effect is off.
- **The stop and wait.** Followed the block count from start to the wait and to its reset at frame end. Both eyes share one count.
- **364 settings.** Counted again: 315 + 21 + 28.
- **The CUT? rows in 13.2.** Searched the engine's scripts, its `tools/`, RS_Avatar, RS_Ballistics and Radiance for a caller of each of the nine functions. None.
- **Bloom is on without Radiance.** Read the engine's default. It is on.
- **The effects are the host's; flashlight and bloom are yours.** Checked the kind of each setting. Right.
- **Sweeps that change play stay in step.** They run on every PC from shared settings. Right.
- **The glow's wave and veins are worked out even where nothing glows.** The order in `main.fp:4159-4170` is as the report says.

## Not settled

No cost here is in milliseconds. "Pays a small price" is read from the amount of work, not timed. How many draws a busy map makes was not measured,
so whether the wait is ever reached is not known.
