# Check of 13_SIM_LANE.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it. The game was run, on the rig's engine (source `85cf93fd`), on the owner's `doom2.wad` and his Brutal Doom, no headset, no sound.
Early runs used another WAD. They were thrown away and run again on his files. **No number in the report comes from them.**

**All 17 citations were opened: 17 OK.** With so few, a second sample was drawn from the quoted timings, which carry the weight here.

**Timings read again in their source** (the lane's notes in the repo's history, and its commit messages):

| # | Quoted | Source says | Verdict |
|---|---|---|---|
| 1 | Sound 11.3 to 3.9 on Sunder, 9.0 to 3.1 on Abandon | The same | OK |
| 2 | Cleanup stutter 28-32 to 1.8 | That is the usual stutter. The longest went 29-39 to 8-18 | **OFF.** The worst case is now in the report too |
| 3 | Handler look-ups 3.41 to 0.05 | The same | OK |
| 4 | Batch 99.5 to 89.0, 60.5 to 53.7 | The same | OK |
| 5 | Spawn events 20.3 to 12.8 | The same | OK |
| 6 | Setting names 1.79 to 0.84 | The same | OK |
| 7 | World check 4.15 to 0.45 | The same | OK |
| 8 | Wall boxes 1.12 to 1.01 | The same | OK |
| 9 | Slow calls 121,268 to 13,521 | The same | OK |
| 10 | Things at rest 62.6 to 64.1, 37.4 to 37.7 | The same (`d0937a70`) | OK |
| 11 | Items and actions 70.3 to 66.1 | The same (`bd31316f`) | OK |
| 12 | Reset "6.4 to about 3.7, then 2.0" | 3.9 to 2.0 (`84f98ce4`). The first number could not be found again | **OFF.** Now "3.9 to 2.0" |
| 13 | Memory pools: no gain, 512 MB held, 322 in use | The same (HO, line 184) | OK |

## What was run

| Run | Result |
|---|---|
| Doom II MAP15, all switches on, then all off | World numbers identical, 1,049 tics |
| Doom II MAP29 | Identical, 699 tics |
| Doom II MAP15 with Brutal Doom | Identical, 1,049 tics |
| MAP15 with Brutal Doom, fourteen self-checks on | No mismatch in any counter, and the world numbers match the run without the checks |
| The lane's portal map, self-checks on | No mismatch in any counter |
| The job system's own test, four builds | Passed |

## What I tried to break

- **"It hangs with Brutal Doom."** For an hour it looked that way: the self-check run never finished. The engine pauses itself when its window loses focus, and my other test runs were taking the focus. Alone, it finished in three minutes. Not a fault.
- **"The four earn nothing."** For three there is a timing on the owner's PC that shows none. For `sim_renderlistkey` it is that his maps have no portals. `sim_portallinks` is the same case and is marked unknown, because Heartland is all portals.
- **"On and off are the same game" says nothing about bugs that need a player.** Nobody moved or shot in these runs. The report says so.
- **The self-check on sounds** had nothing to check: the rig plays no sound.
