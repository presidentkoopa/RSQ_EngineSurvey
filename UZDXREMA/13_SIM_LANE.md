# 13. The sim lane: every `sim_` switch, one by one

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** what does each switch do, is it on, does a netgame depend on it, did it ever make the game faster, and does anything in
`tools/sim_lane` still matter?

**Checked:** the source of all 27 speed switches, the 5 script-engine ones that came with them, the job system, the self-checks and the measuring tools. The lane's own
notes were taken out of the repo on 2026-11-27, but they are still in its history, with numbers measured on your PC. They are quoted here with their commit.
**Run:** the engine itself, on a rig with no headset (REMA's own test build, source `85cf93fd`), on your `doom2.wad`, alone and with Brutal Doom. **Not checked:** nothing was timed
in a headset, and rig timings say nothing about your PC.

**Short names:** `dthinker.cpp`, `p_mobj.cpp`, `p_maputl.cpp`, `p_secnodes.cpp`, `p_sight.cpp`, `portal.cpp`, `p_actionfunctions.cpp` and `sim_mttrace.cpp` are in `src/playsim/`. `p_tick.cpp`, `events.cpp`, `d_net.cpp`
and `g_perfbench.h` are in `src/`. `dobjgc.cpp` and `objslab.cpp` are in `src/common/objects/`. `jobsystem.*` is in `src/common/utility/`. "HO" is the lane's last hand-off, `git show 4507cef6^:SIM_LANE_HANDOFF_2026-11-25.md`.

---

## In plain words

1. This lane tried to make the game itself, monsters and all, run faster **without changing one thing about it.**
2. **It kept that promise.** The same fight with every switch on and every switch off came out identical, tic by tic. Seen here on your Doom II, alone and with Brutal Doom.
3. **About half of the switches earn their place.** The best: sound updates three times faster, memory-cleanup stutters down from 30 ms to 2, the worst ones from about 35 to 13.
4. **Four earn nothing worth having.** One of them, the memory pools, was timed at no gain, marked "stay off", and turned on two days later. It can hold up to 512 MB.
5. The big maps are still slow. On Sunder and Abandon a tic went from about 100 ms to 65. It needs 28 to run at full speed. More small switches will not get there.
6. **A netgame needs three pieces of this lane:** the quick world check, the per-monster dice, and one lift fix. The rest can come and go.
7. The job system (many cores sharing work) is sound. I ran its own tests, with a race checker, and it passed.
8. **The switches should go.** Make the good ones permanent, take out the four, and 27 settings nobody understands are gone.
9. Of the 3.3 MB in `tools/sim_lane`, the tests are worth keeping. The rest is old orders to your PC.

---

## The table

"Self-check" means the switch can run the old way and the new way side by side and compare. "Gain" is on your PC unless it says rig. Sunder is Sunder MAP15 and Abandon is Abandon MAP13, both with your mod list.

| Switch | What it does | On | Self-check | Recorded gain | Netplay | Verdict |
|---|---|---|---|---|---|---|
| `sim_sndindex` | Finds "too many of this sound" without walking all sounds | Yes | Yes | **Sound update 11.3 to 3.9 ms on Sunder, 9.0 to 3.1 on Abandon** (HO) | LOCAL | **KEEP**, make permanent |
| `sim_gcpacing` + 3 numbers | Memory cleanup in small bites | Yes | No, see §2 | **Its usual stutter 28-32 to 1.8 ms, its worst 29-39 to 8-18** (HO). The total is the same | LOCAL | **KEEP**, make permanent |
| `sim_radiusgivecache` | Remembers who is near, for monsters that ask 32 times | Yes | No | **One monster 20.2 to 8.7 ms a tic on Sunder** (2026-11-16) | SYNCED | **KEEP**, make permanent |
| `sim_handlerfind` | Remembers where a mod's event handler is | Yes | No | **3.41 to 0.05 ms on Sunder** (2026-11-16) | SYNCED | **KEEP**, make permanent |
| `sim_spawnevents` | One "something spawned" message instead of one per handler | Yes | No | **20.3 to 12.8 ms on Sunder** (2026-11-16) | SYNCED | **KEEP**, make permanent |
| `sim_idleinventory`, `sim_tickentry`, and 5 `vm_` ones (§4) | Straighter roads into scripts | Yes | No | With the two above: **99.5 to 89.0 ms on Sunder, 60.5 to 53.7 on Abandon** (2026-11-16) | SYNCED | **KEEP**, make permanent |
| `sim_nativeinventory`, `sim_actionentry` | The same, for items and monster actions | Yes | No | In a batch with four more: 70.3 to 66.1 on Sunder (`bd31316f`) | SYNCED | **KEEP**, make permanent |
| `sim_densereset`, `sim_parallelreset`, `sim_usedslots` | Copies "where was it last tic" for everything, on many cores | Yes | Yes | The last step alone: 3.9 to 2.0 ms on Sunder (`84f98ce4`) | SYNCED | **KEEP**, make permanent |
| `sim_denselights`, `sim_denserealtime`, `sim_parallelscan` | Finds the few things with work to do without walking them all | Yes | Yes | Rig: 0.7 to 0.2 ms | SYNCED | **KEEP**, make permanent |
| `sim_bspgrid` | "Which room is this point in", from a grid | Yes | Yes | One look-up 64 to 19 ns, 37,000 a tic on Sunder | SYNCED | **KEEP**, make permanent |
| `sim_namelookup` | Turns text into a name faster | Yes | Yes | 2.4 to 2.0 ms on Sunder (HO) | SYNCED | **KEEP**, make permanent |
| `sim_cvarname` | Remembers which setting a name means | Yes | Yes | 1.79 to 0.84 ms on Sunder (HO) | SYNCED | **KEEP**, make permanent |
| `sim_itersnap` | Scripts that walk the whole level read a list | Yes | Yes | Rig: 3.6 to 2.4 ms with six walks a tic | SYNCED | **KEEP**, make permanent |
| `sim_sightsort` | Sorts what a sight line crosses once | Yes | Yes | None on its own recorded | SYNCED | **KEEP**, small |
| `sim_sightportalprune` | Skips portals a sight line cannot reach | Yes | No | A look that took **minutes** on an Eternity map | SYNCED | **KEEP** (**CORE** with **Q**) |
| `sim_portalplanecheck` | A lift through a portal opens on the same tic everywhere | Yes | No | Not about speed. It fixed a desync | **SYNCED**, a netgame needs it | **CORE**, make permanent |
| `sim_txdice` | Every monster has its own dice | Yes | No | None yet. Groundwork for many cores | **RISK** (`06` §2.4) | Decide, §3 |
| `sim_wordhash` | The world check, faster | Always, whatever it says | Yes | 4.15 to 0.45 ms on Sunder | **CORE** for netplay | **CORE** |
| `sim_blocklines` | Skips walls outside the box | Yes | Yes | 1.12 to 1.01 ms on Sunder (HO) | SYNCED | **CUT?** (**AG**) |
| `sim_slabs`, `sim_slabcap_mb` | Memory pools for things | Yes | No | **None.** "Stay off" (HO) | LOCAL | **CUT?** (**AF**) |
| `sim_dormancy` | Skips things at rest | Yes | Yes | **None:** Sunder 62.6 to 64.1, Abandon 37.4 to 37.7 (`d0937a70`) | SYNCED | **CUT?** (**AG**) |
| `sim_renderlistkey` | Keeps portal lists that did not change | Yes | Yes | **None** on your maps: no portals (HO) | LOCAL | **CUT?** (**AG**) |
| `sim_portallinks` | Tests only the portals nearby | Yes | Yes | **None** on your maps (HO). Not tried on Heartland, which is all portals | SYNCED | **UNKNOWN**, §7 |
| `sim_maxcatchup` | A slow PC runs the world slower instead of freezing | 2 | - | 6.5 s freezes gone (`d_net.cpp:216-222`) | Not used online | **CORE** |
| `job_threads`, `job_pin` | How many helper cores | 0 = all | Yes | - | LOCAL | **KEEP** |
| `sim_mttrace*` | Records what each monster touches | No | - | A measuring tool | LOCAL | **CUT?** (**AH**) |
| `sim_profile*`, `sim_spike*`, `*clock`, `*stats` | Clocks | No | - | Measuring | LOCAL | **KEEP** `sim_profile`; the clocks go with their switches |

---

## 1. Is it really the same game?

The lane's rule is that a switch may not change anything. Two ways to test that, both done here.

**On against off.** The engine can write down a number for the whole world every tic. Same map, same dice, every monster awake and fighting, 20 to 30 seconds. All 27 switches on, then all off:

| Run | Result |
|---|---|
| Doom II MAP15 | **The same game**, 1,049 tics |
| Doom II MAP29 | **The same game**, 699 tics |
| Doom II MAP15 with Brutal Doom | **The same game**, 1,049 tics |

**The self-checks.** Fourteen switches can be set to 2: do it both ways and shout if they differ.

| Run | Result |
|---|---|
| Doom II MAP15 with Brutal Doom, 1,049 tics, all fourteen on | **No difference anywhere.** 2,092,670 wall lists, 1,694,986 room look-ups, 1,476,454 names, 1,567,247 portal lists and 437,192 sleeping things compared |
| The lane's own portal map, 699 tics | **No difference anywhere.** 26,483 portal scans, 41,759 wall lists, 74,236 room look-ups |

The switches with no self-check (`sim_handlerfind`, `sim_spawnevents`, `sim_actionentry`, `sim_tickentry`, `sim_idleinventory`, `sim_nativeinventory`, `sim_radiusgivecache`, `sim_slabs`, `sim_gcpacing`) are covered only by the
first test. The player stood still in both, so moving, shooting and doors opening by hand were not covered. The rig has no sound, so the check on `sim_sndindex` had nothing to compare.

`sim_txdice` was on in every run. It changes the dice on purpose, so on and off cannot match.

## 2. The ones worth knowing

**Memory cleanup (`sim_gcpacing`).** Stock Doom cleans up in lumps of any size. On Sunder one lump was 28 to 32 ms, which is three dropped frames in a headset. This one stops after 1.5 ms and carries on next frame
(`dobjgc.cpp:187-192`). **Of everything in this lane, this and the sound one are the two you can feel.**

**Memory pools (`sim_slabs`).** Things are made from ready-cut blocks instead of asking the system each time (`objslab.cpp:9-12`). The lane timed it: "Slabs timed, no gain, stay off", and on Sunder it filled its whole 512 MB with 322 in use (HO, line 184).
Two days later a clean-up turned on every finished switch, with the note "sim_slabs has no timing yet" (`33c09e4d`). **That note was wrong.** Turning it off costs nothing and gives memory back.

**Things at rest (`sim_dormancy`).** Clever and correct: it proves a corpse has nothing to do and skips it (`p_mobj.cpp:4796-4855`). But the proof costs as much as the work it skips. On your PC the two maps got no faster.

**Slow PCs (`sim_maxcatchup`).** When a tic takes too long, stock runs up to 35 at once to catch up, which makes it worse. Here it runs 2 and drops the rest (`d_net.cpp:3800-3801`). The game turns to slow motion below about 17 frames a second instead of freezing. Alone only. A
netgame must run every tic.

## 3. What a netgame needs

| Piece | Why |
|---|---|
| The quick world check | Every PC compares this number every tic. It is always on; the switch only adds a self-check (`dthinker.cpp:1589`) |
| `sim_txdice` | All players must have the same setting, and nothing checks. Report `06` §2.4 has the detail |
| `sim_portalplanecheck` | Off on one PC, a lift with a portal lets things through a tic early |

**The dice are the one open question.** They were built so that monsters could one day think on several cores. That work never came. Until it does they give nothing, they make old Doom demos play differently, and they are a way for two PCs to
disagree. They are also proven: the netplay suite runs with them on. **The safe move is to fix the value, not to leave it as a setting:** take the switch away and keep the behaviour. Then no two PCs can differ.

## 4. The script engine's five

They came with this lane and are not in the table: `vm_lightcalls`, `vm_directnatives` (`src/common/scripting/vm/vmframe.cpp:67`, `:71`), `vm_devirtualize` (`src/common/scripting/backend/vmbuilder.cpp:896`), `vm_jit_lightframe`, `vm_jit_stringframe`
(`src/common/scripting/jit/jit.cpp:636`, `:450`). All on. They took the slow calls from script into the engine from 121,268 a tic to 13,521 on Sunder (2026-11-16 hand-off). **KEEP, make permanent.** Report `09` §5 has the one known
crash in this area: the script speed-up is switched off for Selaco by name, and the cause was never found.

## 5. The job system

One pool of helper threads that any part of the engine can hand a loop to (`jobsystem.h:1-55`). The rule that keeps netplay safe: each piece may write only its own answer, and answers are added up in order.

- **Used by three loops today** (`p_tick.cpp:907`, `dthinker.cpp:1432`, `:1559`). Its own notes still say nothing uses it (`jobsystem.h:48-50`). Stale.
- **Tested here:** its stand-alone test at 2, 4, 12 and 56 threads, 200 rounds each, plus shorter ones under a race checker and a memory checker. Every answer the same. No fault found.
- The renderer has its **own** helper threads, twice over (`12` §3 and §9). Three pools in one engine is one or two too many. Work order job 3 should use this one.

## 6. The measuring tools

| Tool | What | Verdict |
|---|---|---|
| `sim_profile` | Time per monster class per tic | **KEEP**. It is how you find a mod's slow monster |
| Demo check (`g_perfbench.h:1-34`) | A demo carries the world number of every tic, and playback says where the game went another way | **KEEP**. This is the guard every later change needs |
| `sim_mttrace` | Which monsters could think side by side: 58 to 69% of the time on Abandon | It did its job. The answer is in `tools/sim_lane/mttrace_1127`. The tool is 824 lines and about 60 hooks in busy code. **CUT?** (**AH**) |
| `sim_sightrepeats` | Would remembering sight checks help? | Did its job. Goes with **AG** |

## 7. `tools/sim_lane`: does any of it still matter? (cut line **K**)

| Keep | About 180 KB |
|---|---|
| `jobsystem_test`, the eight `test_*` folders | Real tests. They were used for this report |
| `rig_sp.sh`, `sim_synccmp.py`, `mttrace_report.py`, `mttrace_weights.py` | Scripts to run and compare |

| Can go | About 3 MB |
|---|---|
| 16 `session*_requests` folders, the `.zdl` and `.cfg` files, `headset`, `universal_entropy_rema1116a` | Old orders to your PC, with its folder names in them. The engines they name are gone |
| `mttrace_1127` (1 MB) | Keep the two `report_` files, drop the raw ones |

**Before you say yes to K:** one good thing in the history is not on `main`. The hand-off notes with every number in this report were deleted with the other documents. They stay in history. Nothing needs doing.

## 8. Settings

Where each one is defined is in `data/settings_by_report.tsv`. None of the 27 is in a menu, and none is saved except `sim_maxcatchup`, `job_threads` and `job_pin`. To turn one off you type it at every start. So nobody is relying on them, and making them permanent takes nothing away.

## 9. What looks wrong, worst first

1. **`sim_slabs` is on, was timed at no gain, and can hold 512 MB** (§2).
2. **`sim_txdice` can differ between two PCs** and nothing checks (§3, `06`).
3. **Four switches that never helped are on** (`sim_dormancy`, `sim_blocklines`, `sim_renderlistkey`, `sim_slabs`), about 1,700 lines.
4. **Every one of these was only ever measured on two maps**, with your mods, standing still, on a flat screen. Work order job 5 still stands for the Ledge.

## 10. Doubles and leftovers

| Cut line | What | Size |
|---|---|---|
| **AF** | Memory pools | 444 lines. Up to 512 MB back |
| **AG** | Things at rest, wall boxes, portal lists | About 1,300 lines with their checks and counters |
| **AH** | The many-cores recorder | 824 lines and about 60 hooks |
| **AI** | The 23 good switches, as switches. Their code stays | 23 settings, their clocks, and the old path behind each. Not counted |

**AI is the clean one.** It is what turns this lane from an experiment into part of the engine. Do it after one pass on the Ledge with all on against all off (work order job 5).

## 11. Not settled

| Question | What would settle it |
|---|---|
| Does `sim_portallinks` help on a map that is all portals? | Heartland MAP05, on against off, with `sim_portallinksclock 1`. **Do not cut it before that** |
| Do any of them matter on the Ledge? | Work order job 5 |
| Who still asks 11,100 names a tic on Sunder? | The hand-off left this open |
