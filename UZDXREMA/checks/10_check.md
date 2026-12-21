# Check of 10_EFFECTS.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it. The game was not started.

**Every citation was opened first**, all 67. That pass moved 17 that were off by a few lines, or pointed at the wrong lines of `p_affect.cpp`.

**Sample:** seed `11010`, 20 of 67, drawn after it. **Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Citation | Claim | Verdict |
|---|---|---|---|
| 1 | `p_pooledparticles.cpp:1588-1591` | Stops at once with no particle class | OK |
| 2 | `p_pooledparticles.cpp:102-106` | No spawning online | OK |
| 3 | `p_pooledparticles.cpp:1805-1806` | No player touch online | OK |
| 4 | `p_pooledparticles.cpp:2190-2193` | Density answers for one PC | OK |
| 5 | `hw_framecompute.h:490` | Collision map is 34.6 MB | OK |
| 6 | `hw_levelfield.h:19-22` | It exists on demand | OK |
| 7 | `hw_surfacedamageframe.h:55-59` | 16 pages by default | OK |
| 8 | `hw_surfacedamageframe.h:76` | A page with its smaller copy | OK |
| 9 | `vk_surfacedamage.cpp:283-289` | All pages made in one image | OK |
| 10 | `hw_emissivevolumes.cpp:69` | 128 alive | OK |
| 11 | `hw_cvars.cpp:517` | Heat shimmer on | OK |
| 12 | `p_affect.cpp:226-270` | Limits come from the monster's weight | OK |
| 13 | `p_affect.cpp:873` | Tilts anything that is down | OK |
| 14 | `p_affect.h:71-72` | "Never read by the playsim" | OK. Taken out of the report since |
| 15 | `p_map.cpp:1091` | The hit test reads it | OK, but only when playing alone. Taken out since |
| 16 | `surfacedefs.h:18-41` | Where a surface name comes from | OK |
| 17 | `a_lightgroup.cpp:1-14` | Selaco's live lamps | OK |
| 18 | `p_affect.cpp:163` | The AFFECTDEF lump | OK |
| 19 | `hw_drawinfo.cpp:4620` | No mesh chips in mirrors | OK |
| 20 | `g_levellocals.h:780-785` | Two tics are kept | OK |

## What I tried to break

- **"Nothing here can put co-op out of step."** Looked for anything in the game code that reads an effect queue, the particle ring or the pools. None found.
- **A claim that did not survive: "after an online repair, blades disagree about a knocked-down monster".** This was in the first version, for a few minutes. The hit test does read a height that is not saved (`p_map.cpp:1091`), but online that test is never used: every PC falls back to the plain cylinder (`p_map.cpp:1169-1173`). Taken out here and in the fix list (number 32, not reused).
- **"Asleep until asked."** Read the first lines of each system's frame step: smoke, damage, debris, field, lights, volumes, blindness, ears. Each returns early, or empties and returns.
- **"The first shot may hitch."** Looked for anything that loads the marks or asks for the memory earlier. None found. **How long it takes was not measured.**
- **Memory.** The sum is from the engine's own comments and the page size worked out by hand (16 MiB and a quarter, times 16). Not read off a card.
- **`data/functions.tsv` misses functions with many arguments** (`SpawnParticles`, `PaintSurfaceDamage`, `SpawnEffectLight`, `SpawnEmissiveVolume`), because they are declared with a different macro. Passed on to report 15.
