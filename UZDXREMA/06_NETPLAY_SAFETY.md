# 06. Netplay safety: what can make two players see two different games

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 and iAmErmac's DoomXR (28e693e).
**Question answered:** in a game with friends, every PC runs the whole game by itself. Only what each player does is
sent. What can make two PCs disagree, does the engine notice, and does it repair itself?

**Checked:** the source was read end to end for this area, and the lines cited here were opened. RS_Avatar's scripts were
read where they touch it. **Not checked:** nothing was compiled or run. Every "a player would see" is worked out from
the code. The copy of the repo has no old history, so dates come from comments in the files.

How playing together works is in `05`. What the body and hands look like is in `02` and `03`. This report is only about
staying in step.

A second reader went over every risk and every "is fine" on 2026-12-21. What changed is in `checks/06_check.md`. R0 is his find.

---

## In plain words

1. When you play with friends, each PC plays its own copy of the game. They must match exactly, or you shoot at monsters
   your friend sees somewhere else.
2. **The VR part is built right.** Your hands, head, walking and turning are sent the same way as a button press, and
   every PC works out the same thing from them.
3. The body you wear never changes who gets hit or what you can grab.
4. **Biggest problem: somebody dies and comes back.** The name tag the engine floats over your friend's head upsets the
   dice when it is made again. Soon after, the PCs show two different games.
5. **The repair brings the same problem back.** It loads the host's game on everyone, and the name tags upset the dice
   again at once. A friend who joins late does it too. All of this is from reading the code, not from a run.
6. **The second game of the evening** has its own fault: the PCs start with different leftovers from the first one.
7. The game checks itself all the time and repairs itself. That is good. **But it asks only once.** If a second problem
   comes within ten seconds, the repair is refused, nobody asks again, and the game stays broken until someone comes
   back from the dead, the map changes, or the host fixes it by hand.
8. **A friend with an old copy of the engine can still join.** The number that should stop him was not raised after the
   last changes. He would see endless "out of sync", or a crash.
9. A friend with an edited copy of a mod can join too, if the file names and sizes are the same.
10. The check does not look at ammo, which gun you hold, what is in your holsters, or doors. Those can be wrong quietly.
11. Some things match on every PC but are wrong: rockets from your off hand leave from the main hand, and a friend's
    shots buzz your controllers.
12. None of the big ones needs a redesign. Each is a small fix. No test today would catch any of the top ten.

---

## 1. Every risk, ranked

"Likely" is for friends on the same build, VR and flat mixed, in a private room. "Seen" means the check that runs every
tic (35 times a second) notices. "Repaired" means loading the host's snapshot fixes it.

| # | Risk | Who can cause it | Likely | Seen? | Repaired? | Netplay | Verdict on the part |
|---|---|---|---|---|---|---|---|
| R0 | The engine's own name tags shift the dice (2.0) | any death and return; any repair; any late joiner; with monsters on | **High** | Yes, once a newly made thing rolls | **The repair causes it again.** Then R2 | RISK | KEEP, fix |
| R1 | A game started from the title keeps leftovers of the last one (2.1) | anyone who played something first | **High** | Yes, in seconds | Yes, but the repair sets off R0, and gun seats go missing for a while | RISK | CORE, fix |
| R2 | The repair gives up after one refused request (2.2) | any second fault within 10 seconds | Medium | Yes | **No. Stays broken** | RISK | CORE, fix |
| R3 | Two different builds may play together (2.3) | a friend who did not update | **High** while builds change daily | Sometimes | Only until the next difference | RISK | CORE, fix |
| R4 | A hidden switch set differently on one PC (2.4) | console, launcher or autoexec | Low | Yes | Loops, then R2 | RISK | KEEP, share it |
| R5 | A thing that exists on one PC only (2.5) | a mod's script | Medium, depends on mods | Often only once dice differ | Comes back each time | RISK | KEEP |
| R6 | Same file names and sizes, different contents (2.6) | anyone who edits a mod | Medium | Only once it matters | Loops, then R2 | RISK | CORE, fix |
| R7 | Host changes rules while guests wait in the lobby (2.7) | the host | Low | Yes | Yes | RISK | CORE, fix |
| R8 | A script's button press is lost on one PC (2.8) | mods that press buttons for you | Low | Yes | Yes, each time | RISK | KEEP, fix |
| R9 | Old hands stay in an empty seat (2.9) | flat player taking a VR player's slot | Low | Only if a rule reads them | **No** | RISK | CORE, fix |
| R10 | Script calls that answer for this PC only (2.10) | mods | Low | If it matters | Comes back | RISK | KEEP |
| R11 | The host leaves (2.11) | the host | Always, when he does | Yes | Yes, on purpose | SYNCED | CORE |
| R12 | `-dup` together with VR (2.12) | host's command line | Very low | In step, wrong distance | - | RISK | UNKNOWN |
| R13 | Always-run forgotten for a late joiner (2.13) | always-run players | Low | No | No | RISK | sound only |
| R14 | Windows PC with a Linux PC (2.14) | mixed systems | Very low | Yes | Loops | RISK | UNKNOWN |
| R15 | Memory cleanup at different moments (2.15) | stock engine plus some mods | Very low | If it matters | Yes | RISK | stock |

---

## 2. The risks, one by one

### 2.0 R0: the engine's own name tags shift the dice

> **FIXED 2026-12-21.** A tag is now made with the one-PC-only call. Suite scenario `respawn`. The text below is how it was.

**How the tags are made.** A name floats over each of your friends. A handler that runs in every game makes it
(`wadsrc/static/mapinfo/common.txt:8`). Each PC makes one tag for every living player **except the one sitting at it**
(`wadsrc/static/zscript/otherplayertags.zs:177-192`). It makes them the ordinary way (`:239`,
`wadsrc/static/zscript/visualthinker.zs:63`, `src/playsim/p_effect.cpp:1096-1099`), not the one-PC-only way. The names and health settings
do not matter: the tag is made even when it is hidden (`otherplayertags.zs:185-187`).

**Why that matters.** Every ordinary thing takes the next number from one shared counter on its first turn, and its dice come
from that number (`src/playsim/dthinker.cpp:61-63`). A tag takes one too. While everybody lives, each PC makes the same number of
tags on the same tic, so the counters agree. Then:

| What happens, two players | Numbers handed to tags on the host | On the guest |
|---|---|---|
| Both alive at the start | 1 | 1 |
| The guest dies: the host drops his tag | 1 | 1 |
| The guest comes back: the host makes him a new tag. The guest's own PC never makes one for itself | **2** | **1** |
| A repair puts the host's count and the host's tags on both | 2 | 2 |
| One tic later: the guest's PC throws out the loaded tag for itself and makes one for the host | **2** | **3** |

So every return from death, every repair, every `netplay_load` and every late joiner leaves the PCs at least one number apart. The
clean-up that would empty the tags after a load is skipped after a load (`src/events.cpp:728`), and the load brings the
host's handler with its tags (`src/p_saveg.cpp:1188`). A new map does not reset the counter (R1).

From then on each new thing has a different number on each PC. A fireball rolls its damage in its own turn
(`src/playsim/p_map.cpp:2613`), so it hurts by a different amount. Things that already had a number keep it.

**What a player sees:** a friend dies and comes back. Seconds or a minute later "NETPLAY: out of sync with ...", a jump back, and
soon the same again. If the second one falls inside ten seconds, R2 makes it last.

**Noticed?** Not the tag: the check counts actors, and a tag is not one (`src/playsim/dthinker.cpp:1529-1549`). Only the first
different roll that moves or hurts something.
**In stock?** UZDoom 5 has neither the tags nor numbered dice. With `sim_txdice 0` the tag is harmless.
**How sure:** every link was opened, and the table above was worked through with a small counting script. The game was not run.
**Test:** the suite's `dice` run, plus one player typing `kill` and pressing use to come back. Then the same run with one
`netplay_resync` and no death.
**Cheap guard, not built:** the one-PC-only call exists already, `SpawnClientSideVisualThinker` (`wadsrc/static/zscript/doombase.zs:2858`).

### 2.1 R1: a game started from the title keeps leftovers of the last one

> **FIXED 2026-12-21.** The title start calls `G_NewInit`, which now also clears the dice counter, the gun seats and the last hands.
> Suite scenario `title`. The text below is how it was. One correction: the title is a running level even without a `TITLEMAP`,
> so on every PC the counter had moved before the first game too.

**The hole.** A normal new game first wipes everything the last one left, in `G_NewInit`. Its comment says why: "a host
who played earlier would differ from a freshly started guest" (`src/g_level.cpp:504-510`). `G_DoNewGame` calls it
(`src/g_level.cpp:522-525`). **Starting from the title lobby does not.** `D_StartTitleNetGame` resets the network
counters (`src/d_net.cpp:2541`) and goes straight to `G_InitNew` (`:2567`).

Two pieces of evidence that nothing else covers it:
- `G_NewInit` has two callers only: `src/g_level.cpp:525` and error clean-up, `src/d_main.cpp:2075`.
- Leaving a netgame does not wipe either: `D_LeaveNetGame` frees the level and shows the title (`src/d_net.cpp:2629-2663`).

Hosting is also allowed from inside a single-player level. Only a netgame, an open lobby or a demo recording blocks it
(`src/d_net.cpp:2494-2500`).

**What stays behind:**

| Leftover | Where | Wiped at a title start? | What it changes |
|---|---|---|---|
| The dice counter | `src/g_levellocals.h:1609`; used only at `src/playsim/dthinker.cpp:62` and `src/p_saveg.cpp:1105` | No. `G_InitNew` resets the clock and the seed (`src/g_level.cpp:654-660`), not this | Every monster's dice, from the first tic |
| Gun seats (where a shot leaves your gun) | `src/playsim/p_vrgunseat.cpp:39`; cleared only when a save is read (`:237`, `:254`) | No | The start of a VR player's shots |
| "I already sent this seat" marks | `src/playsim/p_vrgunseat.cpp:281` | No | Seats are not sent again (below) |
| Seated or standing, seat height | wiped by `VRTorso_Clear`, called at `src/g_level.cpp:507` and `src/g_game.cpp:2681` | No. Only the facing starts over (`src/playsim/p_vrtorso.cpp:250`) | Where the holsters hang |
| Holster contents, grabs, touch | wiped at `src/g_level.cpp:508-510` and `src/g_game.cpp:2682-2684` | No | What a hand draws or holds |
| Last known hands | `src/playsim/p_vrhand.cpp:20`, never wiped at all (R9) | No | Hands of a player who sends none |
| A mod's static event handler | not in a save: a save writes the level's own handlers (`src/p_saveg.cpp:1188`) | Up to the mod | Up to the mod |

**Dice.** Each thing in the level gets a number the first time it moves. Its rolls come from that number, the map clock
and the game's seed (`src/playsim/dthinker.cpp:62-63`). If one PC starts counting at 0 and another at 5,000, every number
differs and so does every roll.

**Gun seats.** Before sending a seat again the engine asks "did I send it less than two seconds ago"
(`src/playsim/p_vrgunseat.cpp:364-369`). A new game sets the clock back to 0 (`src/d_net.cpp:548`). The sum goes negative and
the answer stays "yes, just now" until the new game has run as long as the old one. The refresh of the list has the same
fault (`:378`). So:
1. if you have the same player number as last time (a host always does), your own PC still has your seats and sees
   nothing to send (`:385-393`), and your friends' PCs have none, or have **their own** old seats under your number;
2. your shots leave from two places, and the check sees it (`src/d_net.cpp:1452-1462`);
3. if your number is new, no PC has your seats. Everyone agrees, and your guns shoot from the bare controller;
4. after a repair a guest's seats are gone (the host's copy has none), and he still cannot send them, until the clock catches up.

**Who:** anyone. Play solo, then host. Or finish one game with friends, leave, start another. People leave at different
moments, so their counters differ.

**When it is safe:** the first game after starting the program on both PCs. One exception: a mod with a `TITLEMAP`. That is
a real level that runs while people wait (`src/d_main.cpp:2435-2439`), so the counter moves by a different amount on each PC.

**What a player sees:** "NETPLAY: out of sync with ..." in the first seconds, a short stop, and everyone back a second or
two. Then R0: that repair moves the counter again.

**Noticed and repaired?** Yes. The snapshot carries the counter (`src/p_saveg.cpp:1105`), each thing's own number
(`src/playsim/dthinker.cpp:2196`), the seats (`src/p_saveg.cpp:1198`), torso, holsters, grabs and touch
(`src/playsim/p_user.cpp:2710-2714`). Not the last known hands, not static handlers.

**Test that would prove it:** two PCs, monsters on. PC 0 runs `map map01`, waits 300 tics, then `net_host 2`. PC 1 goes
straight to `net_join`. Compare the sync logs. Today's tests always start with `-host` and `-join` at boot
(`tools/netplay/run.sh:58`), so they can never see it.

### 2.2 R2: the repair can give up

> **FIXED 2026-12-21.** A PC that is out of step asks again every three seconds until it is mended (`KeepAskingForResync`). A fault that
> keeps coming straight back doubles the host's wait, up to two minutes, so a broken mod does not reload everybody for ever. Suite
> scenario `repair`. The text below is how it was, and it missed the larger half: step 4's mark went **straight back on after every
> repair**. The checks travel a few tics behind, so those of the split world arrived after the load and marked everyone again, and a
> marked player is not checked. Now checks made before the load are not compared (`ConsistencyValidFrom`).

1. A guest that sees a mismatch marks that player and sends the host one request (`src/d_net.cpp:1369-1383`).
2. While the mark is on, that player is not checked again (`src/d_net.cpp:1357-1360`).
3. The host drops the request without a word if it is busy, not in a level, or **less than 10 seconds have passed since
   the last snapshot began** (`src/d_net.cpp:5842-5845`; the 10 seconds are at `:5586`).
4. The mark comes off when a snapshot loads (`src/d_net.cpp:4908`), when that player spawns again
   (`src/playsim/p_mobj.cpp:7054`), when he joins (`src/d_net.cpp:5747`), or in a new game (`:524`, `:574`).

Nothing asks a second time. The one place that asks is the line that sets the mark (`src/d_net.cpp:1381`), and a search for
callers finds no other. When the world differs, every player is marked in the same moment, because the world's number is
part of every player's check (`:1485-1490`). So one bad moment uses up all the requests.

The request is one packet with no receipt (`src/d_net.cpp:5719-5724`). If it is lost, the result is the same. With two
players two copies go out, so that is less likely.

**What a player sees:** the orange "out of sync" line, no reload, and from then on two different games. It ends when a player next comes back
from the dead, at the next map, or when the host types `netplay_resync` (`src/d_net.cpp:5998`).

**When:** any fault that comes back within 10 seconds. R3, R4 and R6 all do that. R0 and R5 can.

**Test:** on a guest, `netplay_desynctest 1`, wait 5 seconds, `netplay_desynctest 1` again. The README shows one forced
fault repaired in 2.3 seconds (`tools/netplay/README.md`, its own number). Never two.

### 2.3 R3: two different builds can play together

> **FIXED 2026-12-21.** `RemaNetRevision` is 5, and `tools/netplay/revcheck.py` (suite scenario `rev`) goes red when the shared settings, the
> net commands or the `sim_` switches change and the number does not. It cannot see a changed rule behind an unchanged setting: that
> stays the author's job. The text below is how it was.

Joining compares three version numbers. The third is the engine's revision plus `RemaNetRevision` (`src/d_net.cpp:2183`,
`:2281`). The comment gives the rule: raise it "whenever two builds would play or check a netgame differently" (`:2171`).
It stands at 4, set 2026-11-25 (`:2176-2177`).

By the dates written in the code, these came later:

| Change | Date in the code | Where | With one old and one new build |
|---|---|---|---|
| New dice on by default | 2026-11-27 | `src/playsim/dthinker.cpp:51` | different rolls from the first tic |
| "Scripts do not turn my view" | 2026-11-27 | `src/d_netinfo.cpp:97-98` | a new shared setting: see below |
| Holster frame follows scripted turns | 2026-12-03 | `src/playsim/p_vrtorso.cpp:291-295` | holsters hang elsewhere |
| Gun seat command, number 214 | 2026-12-05 | `src/d_protocol.h:348-351` | **the old build stops**: "Unknown net command: 214" (`src/d_net.cpp:4918-4920`) |

**Shared settings travel as a bare list, without names.** The host writes them in name order
(`src/common/console/c_cvars.cpp:1279-1288`) and the guest fills in his own list in the same order (`:1328-1345`). Player
settings work the same way (`src/d_netinfo.cpp:834-858`). If one build has one setting more, **everything after it lands on
the wrong setting**. This is stock behaviour. REMA adds shared settings much more often than stock does.

The file check stops some of these by luck. It covers the engine's own data file, so a build that also changed a script or
a menu is refused. A build that changed only compiled code is let in.

**What a player sees:** his friend gets in, then "out of sync" over and over, or strange rules, or an error box.

**Test:** join the current build with any build made between 25 November and 16 December that has the same data file.
**Cheap guard, not built:** put the build's own commit number in the join check.

### 2.4 R4: a hidden switch set differently on one PC

REMA has 732 new settings that are not shared. Section 3 sorts all of them that game rules read. Three really change the
game:

| Setting | Default | What it changes | Where |
|---|---|---|---|
| `sim_txdice` | on | every dice roll of every monster and object | `src/playsim/dthinker.cpp:53`, `:61` |
| `sim_portalplanecheck` | on | the tic on which a moving lift opens a floor portal | `src/playsim/mapthinkers/dsectoreffect.cpp:136-140` |
| `ee_edf` | on, saved | whether an Eternity mod's own monsters exist | `src/gamedata/edf_load.cpp:51`, `:185` |

**`sim_txdice`: exactly when two PCs could differ.** It is not shared and not saved.

| Way in | Can one PC differ? | Why |
|---|---|---|
| Typed in the console | **Yes** | nothing guards it |
| `+sim_txdice 0` on a command line or in a launcher | **Yes** | same |
| An `exec` or autoexec file | **Yes** | same |
| The settings file | No | it is not saved, so it is never read back |
| A menu | No | no menu names any `sim_` setting |
| A mod's script | No | a script may set an engine setting only from menu code (`src/common/scripting/interface/vmnatives.cpp:1069-1080`) |
| A map script (ACS) | No | those can set mod settings only (`src/playsim/p_acs.cpp:5115-5118`) |
| A mod's `setdefault` line | Same on both, if the files are the same | `src/d_main.cpp:2609-2614` |
| A savegame or the repair snapshot | No | they carry shared settings only (`src/g_game.cpp:3332`) |

**Does anything catch it?** Not the switch. Nothing compares it. The result, yes: the first roll that moves or hurts
something shows up in the check. The snapshot repairs the world and leaves the switch wrong. It breaks again at once, inside
the 10 seconds, and R2 makes it permanent.

The code knows: "must be the same on every machine: every peer starts with the same value"
(`src/playsim/dthinker.cpp:49-50`). Nothing enforces it. Today only the test suite sets it, on every PC alike
(`tools/netplay/suite.sh:172-180`).

`sim_portalplanecheck` is a good fix. In stock, a PC that drew a frame at the right moment let things through a tic early
(the comment at `dsectoreffect.cpp:126-135`). On is safer than off. Only a difference hurts.

`ee_edf` is saved, so one friend can carry it switched off for months. Eternity mods only.

**Test:** the suite's `dice` run with `+sim_txdice 0` on one PC.
**Cheap guard, not built:** send these three with the other shared settings.

### 2.5 R5: a thing that exists on one PC only

In stock, an invisible helper on one PC does no harm if it touches nothing. In REMA every ordinary thing takes a number
from one shared counter when it first moves (`src/playsim/dthinker.cpp:62`). One extra helper on one PC pushes the counter.
Everything that starts later on that PC gets another number and rolls different dice for the rest of the level.

**So REMA made this stock risk worse.** It also made another one better: an extra dice roll by one thing no longer shifts
everyone else's, because each thing has its own dice.

**What takes a number.** It is given on a thing's first turn, not when it is made (`:61-62`, `:2032`).

| Takes one | Does not |
|---|---|
| Every ordinary actor: monsters, shots, items, puffs, lights placed as actors | Anything made with `SpawnClientSide`, or marked `+CLIENTSIDE` |
| A `VisualThinker` made with `VisualThinker.Spawn` or `SpawnVisualThinker` | One made with `SpawnClientSideVisualThinker` |
| A mod's own `Thinker` class | Stock particles and the pooled particles: not things at all |
| | Lights attached to a thing by a data lump (`FDynamicLight`, `src/playsim/a_dynlight.h:255`) |
| | Helpers that no script can name, such as the ones that fade a scorch mark: they are marked one-PC-only when made (`src/common/objects/dobjtype.cpp:76-93`, `:513`) |

So a plain `Spawn`, or a plain `VisualThinker`, that runs only for "my own player" or behind a private setting is not safe. The
engine does it itself with its name tags (R0).

**RS_Avatar does it right, everywhere:**
- a body and helmet for every player on every PC (`rs_avatar/zscript/avatar/handler.zs:36-50`, `:109`, `:245`);
- holster and grab looks with `SpawnClientSide` (`rs_avatar/zscript/gear/look.zs:328`, `:482`; `rs_avatar/zscript/grab/look.zs:30`);
- the mirror refuses to run in a netgame for this very reason (`rs_avatar/zscript/avatar/mirror.zs:79-88`).

**This has already happened with an ordinary Doom mod.** `tools/netplay/compat/README.md` tells of the damage-number mod
Damnums on the owner's PC, 2026-10-31: its numbers were normal things turned to each player's own view, "so two machines
disagreed the first time anything took damage". The repo keeps a repaired copy that uses `SpawnClientSide`. Other mods
that draw per-player extras the same way will do the same.

**Noticed?** At once if the extra thing is an actor linked into the map: it is in the count (`src/playsim/dthinker.cpp:1546-1548`).
A `VisualThinker` is not in the count, so only the dice give it away. **Repaired?** Yes: the counter (`src/p_saveg.cpp:1105`) and each
thing's number (`src/playsim/dthinker.cpp:2196`) are in the snapshot. But a script makes the thing again after every repair. Then R2.
**Test:** a ten-line test mod that spawns one plain actor for `consoleplayer` on one PC, monsters on.

### 2.6 R6: files are compared by name and size, not by contents

Each file gets a fingerprint from its length, its number of entries, and the **names and sizes** of the entries. The
function says so: "This only hashes the directory but not the actual content"
(`src/common/filesystem/source/resourcefile.cpp:313-343`). This is stock.

- A mod loaded as a **folder** counts as length 0 (`:329`). Change `5` to `9` in a script and it still matches.
- A **`.pk3`** also counts its total length. A small edit usually changes the packed length by a few bytes, so it is usually
  caught. Not always.
- REMA's mod download trusts the same fingerprint to say "you already have this one" (`src/d_net.cpp:3001-3008`) and to check
  what arrived (`:3021-3031`).
- `-noverification` on the host turns off the file check, not the version check (`src/common/engine/i_net.cpp:1479-1480`).
  Files loaded with `-optfile` are never compared (`src/d_net.cpp:2190-2191`).

**What a player sees:** nothing, until the changed number is used. Then the R2 pattern.
**Test:** the same folder mod on two PCs, one digit changed on one.
**Cheap guard, not built:** fingerprint the contents of scripts and data lumps.

### 2.7 R7: rules changed while guests wait

> **FIXED 2026-12-21**, with R1. The host tells a guest again when the rules are not the ones that guest has, and he is not ready until he
> says so. The same for the players' own settings, which had a worse fault not described here: at the title this PC's player is number
> 0, so a setting a guest changed while waiting was written over **the host's** on that guest's PC. Suite scenario `title` does both.

A guest gets the host's map, seed and rules once. When he has them the host stops sending
(`src/common/engine/i_net.cpp:1574-1586`; guest side `:1898-1905`). A later change is sent as a game command, and before
the start there is no game to send it in (`src/d_netinfo.cpp:744-770`). So only the host changes.

The normal menu path is safe: it sets everything before the lobby opens
(`src/common/engine/multiplayerlaunch.cpp:264-286`). The gap is the console or the Options menu while people wait. Skill and
deathmatch wait until the level starts, and then change on the host only (`src/g_level.cpp:601`, `:620`).

**Noticed and repaired:** yes. The snapshot carries shared settings (`src/g_game.cpp:3332`, read at `:2970`) and the map. It
skips the ones marked "do not save" (`:2802`), which are the netplay house rules (`src/d_net.cpp:195-255`).
**Test:** host, let one guest in, host types `sv_fastmonsters 1`, start.

### 2.8 R8: a script's button press is lost on one PC

A script can press a button for a player for one tic with `ButtonInject`. The player's turn adds it to his command and
clears it (`src/playsim/p_user.cpp:2077-2081`). To hide network delay, his own PC runs his turn early
(`:2489`), then puts the player back as he was. That backup keeps the script's "hold this button dead" mask but **not the
press** (`:2675-2686`). So on his own PC the press is already gone when the real turn comes. On every other PC it happens.

A long comment says this exact problem is solved, because `player_t::CopyFrom` "IS the prediction backup"
(`src/playsim/p_user.cpp:785-803`). That is out of date. UZDoom 5 backs players up another way (`:2427-2446`), and the only
caller of `CopyFrom` left is save loading (`src/p_saveg.cpp:956`). **Comment and code disagree.** The code wins.

RS_Avatar does not use it. Few mods do.
**Test:** a two-line mod that presses fire for player 1 once a second.

### 2.9 R9: old hands stay in an empty seat

The engine keeps the last known hands of each player slot (`src/playsim/p_vrhand.cpp:20`). If a player sends none, **the last
ones stay** (`:88-101`). `P_ClearVRHands` was written to wipe them when someone leaves, and nothing calls it: the only two
mentions are itself (`:186`) and its header (`src/playsim/p_vrhand.h:100`). The clean-up for a leaving player wipes torso,
holsters, grabs and touch, and not the hands (`src/g_game.cpp:2679-2684`).

So a flat player who takes a VR player's old slot has frozen hands on the PCs that were there before, and none on his own.
Anything that asks `GetVRHand` can then differ: the laser's target (`src/playsim/p_user.cpp:104-129`), touch, grabs, scripts.

The hands are not in the snapshot, so a repair does not help. They are also not put back after the early run described in
R8. That matters only to code that runs before the players' turns, such as a mod's network handler that reads a hand
(`src/g_game.cpp:2095-2101`).

**Test:** a VR player leaves, a flat player joins, a script prints `GetVRHand(0)` on every PC.

### 2.10 R10: script calls that answer for this PC only

Mods can call these from game rules and get a different answer on each PC. Nothing stops them. The warnings are comments.

| Script call | Where | Answers with |
|---|---|---|
| `level.HandPos`, `HandVelAtPoint`, `HandPeakAgeMs` | `wadsrc/static/zscript/doombase.zs:1463-1469` | this headset's live hand |
| `level.GetRawStickMove`, `GetRawStickTurn` | `doombase.zs:1349`, `:1356` | this PC's thumbsticks |
| `level.IsVRInputSuppressed` | `doombase.zs:1490` | this PC |
| `level.JSONProfileLoad`, `JSONProfileGetDouble` | `doombase.zs:1484-1488` | a file on this PC |
| `Globals.Get`, `GetInt`, `Set` | `wadsrc/static/zscript/engine/base.zs:966-973` | a file on this PC (`src/m_misc.cpp:339`) |
| `VRAvatarTable.RigHandPos`, `EyeAboveFloor`, `BodyYaw`, `SocketWorld`, `GetWeaponFit` | `doombase.zs:3277-3419` | this PC's drawn body and saved fit |
| `level.AimBillboard`, `SweepBillboard` | dials read at `src/scripting/vmthunks.cpp:8201`, `:8250`, `:8306`, `:8383` | depends on local `bb_scale`, `bb_tiltbias` |
| `VRTorso.ViewLean` | `src/scripting/vmthunks.cpp:10719-10725` | safe: always 0 online |
| `MSTime`, `MSTimeF` | stock | this PC's clock |
| plain `random()` in a branch for one player | stock | one PC's extra roll. It shifts only other dice **without a name**, and only those thrown outside a thing's own turn (`src/common/engine/m_random.h:71`): event handlers and the player's own weapon code |

The safe versions exist: `GetVRHand`, `GetVRHandInput` and the pawn's own `AttackPos` and `OffhandPos` fields.

**RS_Avatar's use was followed.** Only its fit mode reads local values. The command starts it on every PC, and only the
player's own PC reads sticks and writes numbers (`rs_avatar/zscript/avatar/fitmode.zs:453-464`, `:610-616`).

One weak spot there: "fit my weapon" makes the player unhurtable only if it finds a gun being drawn in his hand. Which hand
it looks at depends on **each PC's own** left-or-right-handed setting (`fitmode.zs:125-140`, `:207-210`). Two PCs could then
disagree about whether he can be hurt. Rare: someone must fit a weapon during a netgame.

### 2.11 R11: the host leaves

A guest takes over. The moves in flight at that moment run differently on the others. The code says so and leaves it to the
repair on purpose (`src/d_net.cpp:958-963`). The `hostleave` test accepts the split and checks that everyone agrees from tic
400 on (`tools/netplay/suite.sh:149-163`). Fine as it is.

If the host's program **dies** instead, guests get "Host unexpectedly disconnected" and the game ends
(`src/common/engine/i_net.cpp:1169-1171`).

### 2.12 R12: `-dup` with VR

`-dup 2` sends half as many commands. It averages looking and walking, not the VR part (`src/d_net.cpp:1758-1792`). Room
walking in the skipped tics is lost, and the rest counts twice. PCs stay in step. The player walks the wrong distance.

### 2.13 R13: always-run after a late join

A reload keeps the run button of players a PC already knows (`src/d_net.cpp:768-771`). A joiner starts from nothing
(`:5730-5736`), and buttons are sent only when they change (`src/d_protocol.cpp:212-242`). So on his PC an always-run player
reads as walking for a while. Speed is not affected. The engine's own scripts use the button for footstep timing only
(`wadsrc/static/zscript/actors/player/player.zs:1951-1955`). `cl_run` is off by default (`src/g_game.cpp:440`).

### 2.14 R14: Windows with Linux

The check compares positions down to the last bit (`src/playsim/dthinker.cpp:1507-1509`). The build is careful: the compiler
may not merge sums on gcc and clang (`src/CMakeLists.txt:222-223`), and the fast, sloppy maths option is kept to drawing files
(`:823`). Two game-side functions still use the system's own trigonometry: REMA's `QueryFloorRegion`
(`src/playsim/p_floorregion.cpp:232`, `:716`, `:751`), which nothing calls today, and a stock one that turns a bone into angles
(`src/playsim/p_mobj.cpp:4688`).

The same build on two Windows PCs: fine, by reading. Windows with Linux: **not settled**. The test suite runs every player
on one Linux PC.

### 2.15 R15: memory cleanup

Unused objects are cleaned up once per drawn frame, so at different moments on each PC. A mod whose clean-up script changes
the game would split it. The engine's own comment names this as a stock risk that stays
(`src/common/objects/dobjgc.cpp:162-174`).

---

## 3. Settings: every one that game rules read and nobody shares

Source: `data/settings.tsv`. Of 777 new settings 45 are shared: 39 by the host and 6 per player. Every reader of the other 732 in
the game code was looked up, twice.

### 3.1 Really changes the game

`sim_txdice`, `sim_portalplanecheck`, `ee_edf`. See R4.

One stock setting does the same: `cl_doautoaim`, saved, one per PC. It decides whether aim help may pick a thing marked
`+NOTAUTOAIMED` (`src/playsim/p_map.cpp:6047`). Nothing in the engine's own files carries that mark, so only a mod can bring it out.

### 3.2 Claims to change speed only

A difference is harmless **if the claim is true**. The code makes the claim; nothing was run here to confirm it.

| Settings | Default | Where | Can it check itself? |
|---|---|---|---|
| `sim_sightsort` | 1 | `src/playsim/p_sight.cpp:102` | yes, value 2 |
| `sim_sightportalprune` | on | `src/playsim/p_sight.cpp:420-445` | no |
| `sim_dormancy` | 1 | `src/playsim/p_mobj.cpp:4856`, `:5065` | yes, value 2 (`:4994-5034`) |
| `sim_bspgrid`, `sim_blocklines` | 1 | `src/playsim/p_maputl.cpp:2539`, `:939` | yes, value 2 |
| `sim_radiusgivecache` | on | `src/playsim/p_actionfunctions.cpp:4119` | no |
| `sim_idleinventory`, `sim_nativeinventory`, `sim_tickentry` | on | `src/playsim/dthinker.cpp:2732`, `:2795`, `:2875` | no |
| `sim_itersnap` | 1 | `src/playsim/dthinker.cpp:3071` | yes, value 2 |
| `sim_handlerfind`, `sim_spawnevents` | on | `src/events.cpp:658`, `:786` | no |
| `sim_actionentry` | on | `src/gamedata/info.cpp:178-204` | no |
| `sim_gcpacing` and its numbers | on | `src/common/objects/dobjgc.cpp:187-192` | no, and the comment says it cannot |
| `sim_portallinks` | 1 | `src/playsim/portal.cpp:1231`, `:1622` | yes, value 2 |
| `sim_renderlistkey` | 1 | `src/playsim/p_secnodes.cpp:480`, `:793` | yes, value 2 |
| `sim_densereset`, `sim_parallelreset`, `sim_usedslots` | 1, on, on | `src/p_tick.cpp:706-715`, `:849-912` | yes, `sim_densereset 2` |
| `sim_denselights`, `sim_parallelscan` | 1, on | `src/playsim/dthinker.cpp:811-813`, `:885-899` | yes, `sim_denselights 2` |
| `sim_wordhash` | 0 | `src/playsim/dthinker.cpp:1492`; always at least 1 when used (`:1589`) | yes, value 2 |

One worry was checked and cleared: do the switches that skip a thing's turn change who gets which dice number? No. The
number is given first (`src/playsim/dthinker.cpp:2032`, `:2084`, `:2150`) and the skip is decided inside that
(`:2950-2952`, `src/playsim/p_mobj.cpp:5065`).

### 3.3 Read by game code, never reaches the game

| Setting | Why it is safe |
|---|---|
| `vr_vunits_per_meter` | The sender scales his own hands (`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:9042-9059`). Online the game uses a fixed 34 (`src/playsim/p_vrgunseat.cpp:219`, `src/playsim/p_user.cpp:230-235`) |
| `vr_control_scheme` | Picks which of your own controllers buzzes (`src/playsim/p_map.cpp:6793`) and what you send about yourself (`src/playsim/p_vrgunseat.cpp:332`) |
| `vr_height_adjust` | Added by the sender before the height goes out (`vk_openxrdevice.cpp:9059`, `:9073`) |
| `puristmode`, `vr_override_weap_pos` | Read in the single-player branch only (`src/playsim/p_user.cpp:145-161`) |
| `use_action_spawn_yzoffset` | Behind "not in a netgame" everywhere (`src/playsim/p_mobj.cpp:9109`, `src/playsim/p_map.cpp:6983`, `:7453`, `:7955`, `wadsrc/static/zscript/actors/attacks.zs:519`) |
| `use_mode`, `vr_recoil`, `vr_momentum`, `vr_momentum_threshold`, `vanilla_melee_attack` (from DoomXR, saved, per PC) | Same (`src/playsim/p_map.cpp:8540-8545`, `:8661-8666`, `src/playsim/p_actionfunctions.cpp:1283`, `wadsrc/static/zscript/actors/player/player.zs:1449`, `:1460`, `:1833`) |
| `sim_maxcatchup` | Only outside netgames (`src/d_net.cpp:3800`) |
| `net_debug_packetbudget`, `net_debug_spillbudget`, `net_statechunk` | Change only what this PC sends |
| `cl_predict_*`, `cl_rubberband_*` | The early run, which is thrown away |
| `bb_scale`, `bb_tiltbias` | Drawing, and two script calls (R10) |
| every `*_debug`, `*_diag`, `*_log` | Print only |

### 3.4 Correctly shared

Every number the VR rules use is shared: melee, touch, reach and swing (`src/playsim/p_vrtoolkit.cpp:40-50`), the shot clamp
(`src/playsim/p_map.cpp:314`), shield deflect (`src/playsim/p_guard.cpp:47`), the `affect_` family
(`src/playsim/p_affect.cpp:49-76`). Per player: eye height, seated, left-handed, holster reach, script turns and tracked aim
(`src/d_netinfo.cpp:79-98`). The holster code reads each player's own copy, never this PC's (`src/playsim/p_vrtorso.cpp:166-188`).

None of the settings in 3.1 or 3.2 is in a menu. `sim_maxcatchup` is the only `sim_` setting that is saved.

---

## 4. Looked dangerous, is fine, because

### 4.1 A hand's path from controller to game

| Step | Where | Same on every PC? |
|---|---|---|
| Controller read, every drawn frame | `vk_openxrdevice.cpp` | No, local |
| Written straight onto the player's hand fields | `vk_openxrdevice.cpp:6222`, `:6241`, `:6306`, `:6397`, `:6480` | **Never happens in a netgame**: all five are blocked |
| Same thing in the shared VR code | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:1552`, `:1564` | Blocked in a netgame |
| Same thing in the SteamVR driver | `src/rendering/gl/stereo3d/gl_openvr.cpp:3290`, `:3306`, `:3382` | Blocked in a netgame |
| Two aim helpers the drawing code hangs on your player | `hw_vrmodes.cpp:1554-1555` | **Not blocked**, but harmless: in a netgame they answer with the plain angles (`:1470-1475`), and every shot path tests for a netgame before using them |
| Rounded and put in the command, once a tic | `vk_openxrdevice.cpp:9038-9120` | Yes, from here on |
| Kept for scripts | `src/playsim/p_vrhand.cpp:73-121` | Yes (but R9) |
| Turned into hand, gun and head positions | `src/playsim/p_user.cpp:199-302` | Yes |
| Shots | `src/playsim/p_map.cpp:6814-6877` | Yes |

The switch between "local" and "by command" is `VR_InputViaCommand()`, true in every netgame
(`src/QzDoom/qzdoom_common.cpp:145-148`).

### 4.2 The avatar

Does the body you wear, or its fit, ever decide a result? **No.** What was followed:

| Question | Answer |
|---|---|
| Where is a holster? | Worked out from the command's head and hands plus shared player settings (`src/playsim/p_vrtorso.cpp:166-193`, `:223-300`). Its size: a table times body scale times reach (`src/playsim/p_vrgear.cpp:381`) |
| Where does body scale come from? | Your measured eye height, a shared setting, held between 0.7 and 1.3 (`src/playsim/p_vrtorso.cpp:185-189`). Not the model |
| What can a hand grab, and how heavy is it? | A data lump, the thing's own mass, or its size (`src/playsim/p_vrgrab.cpp:379-394`) |
| Where is a shield? | A script says so (`src/playsim/p_guard.cpp:338-368`). A plate measured from a model comes from the files, so it is the same everywhere |
| Where does a shot start? | The hand from the command, moved by the player's shared gun seat (`src/playsim/p_user.cpp:294-301`) |
| Melee and touch? | The same hands, shared settings (`src/playsim/p_vrtoolkit.cpp:40-50`) |
| Which body exists? | One per player on every PC, from that player's shared choice (`rs_avatar/zscript/avatar/handler.zs:50-60`, `:109`). It cannot bump into or block anything (`rs_avatar/zscript/avatar/actor.zs:28-35`) |

A search of the five rule files (`p_vrgear`, `p_vrgrab`, `p_vrtoolkit`, `p_vrgunfit`, `p_vrtorso`) for the drawn body, the
avatar table, models and drawing state found nothing.

### 4.3 The rest

| Looked dangerous | Is fine, because |
|---|---|
| Walking around your room | It is in the command, and every PC moves you on the same tic (`src/playsim/p_user.cpp:2203-2210`). A lock guards the shared numbers (`src/QzDoom/qzdoom_common.cpp:142-190`) |
| Pointing to teleport | Sent as a command; nothing moves early (`src/g_game.cpp:1396-1408`) |
| Shots pulled back out of a wall | Uses the sent head and hand and a shared setting (`src/playsim/p_map.cpp:303-345`) |
| Head position in game rules | Used online only when rebuilt from the command (`src/playsim/p_map.cpp:278-284`) |
| Laser target | Traced in the tic from the sent hand; drawing no longer writes it (`src/playsim/p_user.cpp:96-129`) |
| VR numbers left over from the early run | Put back with the player (`src/playsim/p_mobj.cpp:556-579`, `src/playsim/p_user.cpp:2710-2713`). The comment there records that this leaked once |
| "Hit what you see" shapes made from pictures | Off in netgames; the plain cylinder is used (`src/playsim/p_map.cpp:1169-1198`). A script can ask for the picture with `RS_DRAWNQ_LOCALOK` (`:1173`); nothing in the engine does |
| Scorch marks that fade (`cl_maxdecals`, `cl_missiledecals`, `cl_bloodsplats`, `cl_spreaddecals`: saved, per PC) | Friends with different settings have different numbers of fading helpers. Those helpers take no dice number (2.5) |
| Swatting a rocket with a local swing | Refused online unless the caller says it is safe (`src/playsim/p_affect.cpp:344-350`) |
| Particles touching the player, or spawning things | Both blocked in a netgame (`src/playsim/p_pooledparticles.cpp:1805-1806`, `:102-106`). They use their own dice (`:479-481`) |
| VR and flat together | Decided per player from a shared setting (`src/playsim/p_user.cpp:145-153`) |
| Shields, strikes and physics left from the last map | Wiped on every level load (`src/p_setup.cpp:413`, `:440`, `:654`, `:686`) |
| The check running on many cores | It adds numbers up, and order does not change a sum (`src/playsim/dthinker.cpp:1462-1467`, `:1563`) |
| Voice chat | Separate packets, never in the game (`src/d_voice.cpp:9-11`) |
| Muzzle sizes for the avatar's guns | A data lump, not a setting (`src/playsim/p_vrgunfit.h:19-21`) |
| Gun seats recorded on one PC | Sent as commands and kept per player (`src/playsim/p_vrgunseat.cpp:353-362`), except after R1 |

Work spread over several cores: the tick itself runs in order on one core. The parts that are shared out give a sum or a
sorted list. For the check this is safe by design. For the others it is claimed, not proved here (see the tick report).

---

## 5. What the check can and cannot see

Every tic each PC turns its world into one number per player and they are compared (`src/d_net.cpp:1480-1493`).

| Seen | Not seen |
|---|---|
| Every actor in the level: place, speed, facing, health, picture, state timer (`src/playsim/dthinker.cpp:1505-1519`) | What kind of thing it is, its size, its target. Things that are not actors (visual thinkers), or not linked into the map |
| Each player's place, health, crouch, both hands, head, gun direction (`src/d_net.cpp:1452-1475`) | **Ammo, weapons, items, which gun is out** |
| Four of the engine's dice (`src/d_net.cpp:1405-1412`) | All other dice, and the dice counter |
| | Doors, lifts, lights, map script variables |
| | Holsters, torso, grabs |
| | Every variable inside every mod |

So a wrong ammo count can sit there quietly until someone fires.

Stock checked only the player's place, facing, health and those four dice. This is much better.

Only guests can notice. The host's numbers are taken as right (`src/d_net.cpp:1376-1381`).

The repair fixes everything that is in a savegame. It does not fix: last known hands, static handlers, local settings,
"do not save" settings, `Globals` files.

---

## 6. What the tests prove, and what nothing tests

`tools/netplay/suite.sh` has 19 runs, plus 2 with a mod set (13 when this was written). The full table is in `05`, section 20.

| Risk | Tested today? |
|---|---|
| R0 name tags and dice | Yes, `respawn` (since 2026-12-21) |
| R1 second game from the title | Yes, `title` (since 2026-12-21) |
| R2 two faults in ten seconds | Yes, `repair` (since 2026-12-21) |
| R3 two builds | By hand, 2026-12-21: refused with "Engine mismatch: host expected 5.0.5, got 5.0.4". `rev` guards the number |
| R4 switch differs on one PC | **No.** `dice` and `diceoff` set it on all (`tools/netplay/suite.sh:172-180`) |
| R5 thing on one PC only | **No** |
| R6 edited file | **No** |
| R7 change in the lobby | Yes, `title` (since 2026-12-21) |
| R8 injected press | **No** |
| R9 flat player into a VR seat | **No.** `latejoin` adds a new slot (`tools/netplay/suite.sh:136-147`) |
| R11 host leaves | Yes |
| Hands, shot clamp, room walking, bad network, level change, load, leave, late join | Yes |
| RS_Avatar in a real headset with a flat friend | By hand, once: 4,175 matching tics (`tools/netplay/README.md`, its own number) |
| Two real homes over the internet; router; voice; mod download; password; kick | **No** |

Most runs have no monsters. Only `stress`, `dice`, `diceoff` and `netset` do.

---

## 7. What looks wrong: the same on every PC, but wrong

Nobody goes out of step here. A player still notices. Most serious first.

1. **Rockets and plasma from your off hand leave from your main hand.** The code uses the off hand only when it is not a
   netgame (`src/playsim/p_mobj.cpp:9041-9053`). Bullets were fixed and use the real off hand
   (`src/playsim/p_map.cpp:6816-6829`). The direction is the hand your PC chose to send as "the aim": the off hand if it
   fires alone, the main hand if both fire (`src/g_game.cpp:258-286`, `:1482-1500`). With a gun in each hand, both follow the
   main hand.
2. **Mods that ask for the off hand's direction get the main hand's.** `OffhandDir` answers with the main aim online
   (`src/playsim/p_actionfunctions.cpp:9437-9454`, `:9476-9479`). Its comment says the off hand "is not networked"
   (`:9425-9427`). It is now (`src/playsim/p_user.cpp:260-268`). Any two-handed weapon mod that uses the call shoots wrong in
   co-op.
3. **A friend's shots buzz your controllers.** The buzz runs for any player's shot. Only the kick next to it asks whose shot
   it is (`src/playsim/p_map.cpp:6791-6805`, `src/playsim/p_mobj.cpp:9155-9174`). `vr_shot_haptics`, on by default, turns off
   all of it, yours too (`src/playsim/p_map.cpp:6737-6739`).
4. **The healing buzz goes off all the time in co-op.** One "last health" number is shared by all players
   (`src/playsim/p_user.cpp:2103-2116`, `:2251`). Two players with different health set it off every tic.
5. **A guest keeps the host's rules afterwards.** The host's shared settings replace his (`src/d_net.cpp:2341-2345`), and leaving
   does not put them back (`:2629-2663`). They are then saved as his own (`src/gameconfigfile.cpp:990-996`).
   `D_LeaveNetGame` is REMA's; UZDoom 5 has no function of that name.
6. **SteamVR on the OpenGL renderer sends no hands.** Only the Vulkan OpenXR device fills them in
   (`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.h:225`; the base does nothing,
   `src/common/rendering/hwrenderer/data/hw_vrmodes.h:412`). The OpenVR one is built (`src/CMakeLists.txt:1088`) and has none.

---

## 8. Better or worse than stock UZDoom 5

| Stock weakness | In REMA |
|---|---|
| The check sees players and four dice only | **Better**: the whole world |
| Going out of step ends the game in practice | **Better**: message and automatic repair (but R2) |
| Nobody can join a running game | **Better**: late join |
| One thing's extra dice roll shifts everyone's | **Better**: own dice per thing |
| One extra thing on one PC is mostly harmless | **Worse**: it shifts dice (R5), and the engine's own name tags do it (R0) |
| Drawing decides when a floor portal opens | **Better**: fixed |
| Files compared by name and size | Same, and the mod download now trusts it too |
| Shared settings sent without names | Same, but REMA adds more of them and does not raise the number (R3) |
| Every netgame starts in a fresh program | **Worse**: starting from the title brings R1 |

---

## 9. Doubles and leftovers

| What | Lines | Evidence | Verdict |
|---|---|---|---|
| The old world check behind the new one | 19, `src/d_net.cpp:1431-1449` | The call above it always answers "done" (`src/playsim/dthinker.cpp:1602` is its only exit), so this can never run | CUT? |
| `P_ClearVRHands` | 5, `src/playsim/p_vrhand.cpp:186-190` | No caller. Do not cut: **call it** (R9) | KEEP |
| The comment on `CopyFrom` | 15, `src/playsim/p_user.cpp:786-801` | Its only caller is `src/p_saveg.cpp:956` | Wrong comment |
| The comment on `OffhandDir` | 3, `src/playsim/p_actionfunctions.cpp:9425-9427` | See section 7 | Wrong comment |
| Body trackers in the command | about 60 | See `05`, section 2.3 | CUT? |

---

## 10. Not settled

| Question | What would settle it |
|---|---|
| Does R0 happen as read? | One run with monsters where a player dies and comes back, and one with `netplay_resync` |
| Do the "speed only" switches in 3.2 really change nothing? | The suite with one of them off on one PC, one at a time |
| Windows with Linux | One long run, one PC of each |
| How much a player notices of R1 | The test in 2.1 |
| What guests see when the host's PC loses power | Pull the cable once |
| Which ordinary mods use the local-only calls in R10 | Those calls are REMA's own, so only mods written for REMA can |
