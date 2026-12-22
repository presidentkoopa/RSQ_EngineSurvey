# 22 — Netplay and sync rules for mods

> **QuestZDoom has no netplay** (the owner, 2026-12-21: "qzd has no netplay"). The old Doom network code is still in the
> source, but the app never starts it. A mod for QuestZDoom is a single-player mod: none of the
> rules below apply to it. This report only describes that unused code.

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag.

Paths prefixed `QuestZDoom:` are in the wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`
(the Quest native OpenXR layer, whose engine submodule is pinned to this engine tag). Unprefixed paths are
the engine repo.

**The question:** what must a mod do, and never do, to stay in sync in a QZD 17.3 netgame, and which VR
data is even shared between machines?

**How to read this.** Each capability is labelled the way the rest of this survey does it:
**EXISTS** (shipped, works as is), **BUILDABLE** (works with mod code), **HACK** (works, but through a
side door with a cost) or **WALL** (the engine cannot do it; the missing piece is named). Cost is **S / M / L**
for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** No two-machine
session was played. Where the source does not settle a point, it is listed in "Not settled" with the test
that would settle it.

**Already covered elsewhere, linked and not repeated here:** Part One of
`VR_MELEE_ON_QUESTZDOOM_2026-10-24.md` has the tic order (§2.1), the hook table (§2.2), the byte-level
`NetworkBuffer` recipe (§7.2) and a list of RNG consumers in melee code (§7.3). This report states the rules
those sections rely on, and adds what they do not have: every `DEM_` command, the consistency check in
full, player prediction, the scope loopholes, the complete list of machine-local values, and the trace of
the VR fields.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Deterministic play-scope mod code that stays in sync by itself | EXISTS (lockstep; you keep it by following §12) | S | §2, §12 |
| 2 | Send a ui decision to every machine (`SendNetworkEvent`, 3 ints) | EXISTS | S | §6.1 |
| 3 | Send a typed payload (`SendNetworkCommand` / `SendNetworkBuffer`) | EXISTS (`version "4.12"`+) | S | §6.1 |
| 4 | Send one bit per tic with no script at all (`BT_USER1`..`BT_USER4`) | EXISTS | S | §6.3 |
| 5 | Per-player setting every machine agrees on (`user` cvar) | EXISTS | S | §6.2 |
| 6 | Game-wide setting every machine agrees on (`server` cvar) | EXISTS (only a settings controller can change it) | S | §6.2 |
| 7 | Local-only setting for HUD and feel (`nosave` cvar) | EXISTS; reading it in play scope desyncs | S | §3.6, §6.2 |
| 8 | Random numbers that are the same on every machine | EXISTS (`random[...]`, `frandom`, `random2`, `randompick`) | S | §5 |
| 9 | Random numbers for ui that cannot touch the playsim | EXISTS (`crandom`, `cfrandom`, `crandom2`, `crandompick`, `cfrandompick`) | S | §5 |
| 10 | Read another player's buttons, yaw, pitch, movement | EXISTS (`players[i].cmd`) | S | §3.1 |
| 11 | Read **another player's hand or head pose** | **WALL**: never transmitted, never written for that player | — | §7 |
| 12 | Read **my own** hand pose in play scope and stay in sync | **WALL** in a netgame and in a demo: the value exists on one machine only. Single player: works (§7.4) | — | §7 |
| 13 | Replicate my hand pose to all machines from mod code | BUILDABLE (ui reads at render time, net command carries, play applies). By code reading; the example was not compiled | S (about 2 KB/s per player) | §7.5 |
| 14 | Stock QZD weapons in a netgame with a VR player | **Not sync-safe by code reading.** The `PlayInVR` branches (melee turn, `A_SetAngle`, 180 turn) differ between machines on every tic. The hand-aim branches differ only when prediction timing lets the local values reach the playsim; while it does not, hand aim is dead on the owner's machine too. Single player is not affected | — | §7.3, §7.4 |
| 15 | Mid-game join | **WALL**: players are fixed at the handshake | — | §9 |
| 16 | Spectators | **WALL**: no such state in this source | — | §9 |
| 17 | Detect that a desync happened | EXISTS (`PlayerInfo.inconsistent`, a HUD line); no repair | S | §2.4 |
| 18 | Save in a netgame | EXISTS (every machine saves). Load from the menu is refused | S | §10 |
| 19 | Demos | EXISTS; same rules as netplay, plus `consoleplayer` is replayed | S | §10 |
| 20 | Read game rules (`deathmatch`, `teamplay`, `sv_*`, skill) | EXISTS | S | §11 |

**Single player is not touched by rows 11 to 16.** Started with neither `-host` nor `-join` (the stock Quest
command line has neither, `QuestZDoom:assets/commandline.txt:1`), the engine sets `netgame = false`
(`src/common/engine/i_net.cpp:1020-1022`). There is then one machine, and player prediction, which is what
hides the hand pose from the playsim in a netgame, never runs (`src/playsim/p_user.cpp:1486-1496`). Hand aim,
room-scale movement and play-scope reads of the VR fields work there as the other reports describe (§7.4).
The rules in §12 matter to a single-player mod only if it must also survive a netgame or a demo.

---

## 1. Eight facts that shape everything

1. **Lockstep, inputs only.** Each machine sends, per tic, a 2-byte checksum, its queued `DEM_` commands and
   one delta-packed `usercmd_t` (`src/d_net.cpp:1277-1285`). No actor state is ever sent. Every machine
   runs the same `G_Ticker` on the same inputs (`d_net.cpp:2032-2033`) and must reach the same result.
2. **A tic cannot run until every node has delivered it.** `TryRunTics` computes the lowest tic all nodes
   have (`d_net.cpp:1919-1938`) and waits (`d_net.cpp:1975-2006`). One slow machine stalls all of them.
3. **The check is weak and late.** It compares four engine RNG seeds plus one player's position, yaw, pitch
   and health, as 16 bits, 36 tics after the fact (`src/g_game.cpp:1230-1237`, `:1407-1424`;
   `src/common/engine/i_net.h:20`). A mod can be out of sync for a long time before the engine notices,
   and many differences are never noticed.
4. **A desync is not repaired.** The only reaction is `players[i].inconsistant = <tic>`
   (`g_game.cpp:1410-1413`) and a green "Out of sync with:" line on the HUD
   (`src/g_statusbar/shared_sbar.cpp:1242-1271`). Play continues, diverged.
5. **The compiler stops play from reading ui data, not from reading the machine.** The scope barrier only
   forbids reading `ui` fields outside ui and writing or calling across sides
   (`src/common/scripting/core/scopebarrier.cpp:180-208`). `consoleplayer`, any non-user cvar, the screen
   size, the wall clock and the VR fields are all readable from play scope (§3.6).
6. **The VR pose is written by the renderer, for the local camera's player only.** All writers start from
   `r_viewpoint.camera->player` (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:434`,
   `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:551`, `src/rendering/gl/stereo3d/gl_openvr.cpp:2406`).
   No field of the pose is in `usercmd_t` (`src/d_protocol.h:64-73`), in any `DEM_` command (§3.2) or in the
   savegame (§7.2).
7. **The engine itself breaks rule 5 with the VR fields.** Stock hitscan, projectile, rail, use and melee
   code branch on `OverrideAttackPosDir` and `PlayInVR` inside the playsim (§7.3). A mod cannot change that.
8. **In a netgame your own pawn is simulated twice.** `P_PredictPlayer` re-runs `P_PlayerThink` and the
   pawn's `Tick` for the not-yet-confirmed tics, then rolls back only the pawn, the `player_t` and the RNGs
   (`src/playsim/p_user.cpp:1482-1513`, `:1566-1596`, `:1646-1670`). Side effects outside those survive the
   rollback (§8). The rollback also wipes what the renderer wrote to the pawn in between, the VR fields
   included (§7.4).

---

## 2. The network model as this source implements it

### 2.1 Topology and start

- Two modes: peer to peer (default) and packet server (`d_net.cpp:96-97`; chosen by `-netmode` on the host,
  `d_net.cpp:1728-1734`). Up to 8 nodes and 8 players (`i_net.h:18`, `src/doomdef.h:67`).
- A game is started with `-host <n>` / `-join <address>` (`src/common/engine/i_net.cpp:1007-1017`). With
  neither, `netgame` and `multiplayer` are false (`i_net.cpp:1020-1022`).
- The handshake compares one number, `NETGAMEVERSION` (`d_net.cpp:1473-1478`; value 236,
  `src/version.h:63`). The host then sends `ticdup`, the net mode, the start map, **the RNG seed** and
  **every `CVAR_SERVERINFO` cvar** (`d_net.cpp:1559-1568`); clients apply them (`d_net.cpp:1494-1500`).
  Each node also sends its userinfo string (`d_net.cpp:1529-1535`).
- **Nothing in the handshake checks that both machines loaded the same files.** Search run:
  `grep -n -i "md5\|checksum\|hash\|wad" src/d_net.cpp src/common/engine/i_net.cpp` gives no hit in the
  handshake. Widened: `grep -n -i "fileSystem\|iwad\|pwad\|GetHash\|crc\|adler"` over `src/d_net.cpp`,
  `src/d_net.h`, `src/d_netinfo.cpp`, `src/d_protocol.cpp`, `src/d_protocol.h`, `i_net.cpp` and `i_net.h`
  finds only an unused `#include "m_crc32.h"` (`i_net.cpp:72`). The pre-game packet holds node addresses and
  player numbers only (`i_net.cpp:143-160`), and the setup packets hold the version, userinfo, map, seed and
  server cvars (`d_net.cpp:1519-1568`). Two machines with different mod versions will start and then drift.
- All players exist from the first tic: `playeringame[i] = true` for `i < numplayers`
  (`d_net.cpp:1767-1768`).

### 2.2 What is built and sent each tic

`NetUpdate` (`d_net.cpp:960`) runs from `TryRunTics` and from `D_Display` (`src/d_main.cpp:922`). For each
new tic it calls `G_BuildTiccmd` into `localcmds[]` (`d_net.cpp:1008`), then packs, per destination node
and per tic (`d_net.cpp:1264-1305`):

| Piece | Source | Lines |
|---|---|---|
| 2 bytes: consistency value | `localcmds[].consistancy` | `d_net.cpp:1277` |
| The tic's special stream: every `DEM_` command queued since the last tic | `specials.streams[]` | `d_net.cpp:1279-1283` |
| One `DEM_USERCMD` or `DEM_EMPTYUSERCMD` with only the changed fields | `WriteUserCmdMessage` | `d_net.cpp:1284-1285`, `src/d_protocol.cpp:363-392` |

The packet header is described in the comment at `i_net.h:29-46`. With `ticdup > 1` movement is averaged
and buttons are OR-ed across the duplicated tics (`d_net.cpp:1023-1081`).

`usercmd_t` is the whole of a player's input: `buttons` (32 bits), `pitch`, `yaw`, `roll`, `forwardmove`,
`sidemove`, `upmove` (`d_protocol.h:64-73`). `ticcmd_t` adds the 16-bit `consistancy`
(`d_protocol.h:241-245`).

Anything a script or console command wants every machine to do goes through `Net_WriteInt8/16/32/64`,
`Net_WriteFloat`, `Net_WriteDouble`, `Net_WriteString`, `Net_WriteBytes` (`d_net.cpp:2090-2129`), which
append to the special stream of the tic being built.

### 2.3 What happens on receipt, in order

`G_Ticker` (`g_game.cpp:1243`), once per tic, on every machine:

```
players that left are removed, players that must (re)spawn are spawned      g_game.cpp:1249-1261
pending game actions (new level, save, load ...)                            g_game.cpp:1272-1358
rngsum = StaticSumSeeds()                                                   g_game.cpp:1367
bot master (does work on the arbitrator only)                               g_game.cpp:1370
for each player in game:                                                    g_game.cpp:1372
    RunNetSpecs(i)  -> Net_DoCommand for each queued DEM_ command           g_game.cpp:1379-1382
    write the demo, or read the ticcmd from the demo                        g_game.cpp:1383-1398
    consistency compare, then compute the new value                         g_game.cpp:1407-1424
UiTick   (ui, local)                                                        g_game.cpp:1429
P_Ticker (play)                                                             g_game.cpp:1436
PostUiTick (ui, local)                                                      g_game.cpp:1470
```

`RunNetSpecs` decodes the stream and calls `Net_DoCommand(type, &stream, player)` with the **sender's**
player number (`d_protocol.cpp:493-512`). That number is what a mod sees as `ConsoleEvent.Player` and
`NetworkCommand.Player`.

`P_Ticker` (`src/p_tick.cpp:78`) then runs, per level: `P_PlayerThink` for every player
(`p_tick.cpp:166-168`), `WorldTick` (`:171`), `Level->Tick` (`:172`), all thinkers including every
`Actor.Tick` (`:173`), specials (`:178`), and advances `Level.time`, `maptime`, `totaltime` (`:182-184`).
The status bar ticks last (`:190`). The full order with the render side is in the melee deep dive, Part
One §2.1.

### 2.4 The consistency check, exactly

- When a machine builds its ticcmd it copies its **own** stored value for its **own** player into the
  command: `cmd->consistancy = consistancy[consoleplayer][(maketic/ticdup)%BACKUPTICS]`
  (`g_game.cpp:692`).
- When a machine runs tic T for player i it compares the value that arrived in player i's command with
  the value it computed itself for player i one buffer lap earlier (`g_game.cpp:1410`). `BACKUPTICS` is 36
  (`i_net.h:20`), so the comparison is about one second late. It is skipped for bots, during demo
  playback and for the first `BACKUPTICS*ticdup` tics (`g_game.cpp:1407-1410`).
- The value is `rngsum + int((X+Y+Z)*257) + Yaw.BAMs() + Pitch.BAMs()`, XOR `health`, of player i's pawn
  (`g_game.cpp:1416-1418`), stored into a `short` (`g_game.cpp:205`). With no pawn it is `rngsum` alone
  (`g_game.cpp:1422`).
- `rngsum` is the sum of the seeds of four engine RNGs only: `pr_spawnmobj`, `pr_acs`, `pr_chase`,
  `pr_damagemobj` (`g_game.cpp:1225-1237`), declared as `"SpawnActor"` (`src/playsim/p_mobj.cpp:152`),
  `"ACS"` (`src/playsim/p_acs.cpp:543`), `"Chase"` (`src/playsim/p_enemy.cpp:64`) and
  `"ActorTakeDamage"` (`src/playsim/p_interaction.cpp:89`).

**What a desync looks like to the engine.** On mismatch: `players[i].inconsistant = gametic -
BACKUPTICS*ticdup` (`g_game.cpp:1412`). The line that would clear it each tic is commented out
(`g_game.cpp:1409`); it is reset only when the player spawns (`p_mobj.cpp:5746`).
`DBaseStatusBar::DrawConsistancy` prints "Out of sync with:" and the names while it is non-zero
(`shared_sbar.cpp:1242-1271`, called at `:1236`). There is no resync, no abort and no event. ZScript can
read the field as `PlayerInfo.inconsistent` (`wadsrc/static/zscript/actors/player/player.zs:3081`;
exported at `p_user.cpp:1888`). The value differs per machine, so use it for display only.

**What the check does not see.** A mod RNG, a monster's position, an inventory count, a mod's own
variables. A difference in those is detected only when it later changes one of the four seeds or a
player's position, angles or health. Treat "no desync message" as weak evidence.

### 2.5 Stalls

If no tic can be run for 3 seconds, `Net_CheckLastReceived` marks the late node's player
`waiting = true` and requests a resend (`d_net.cpp:2047-2083`). `PlayerInfo.waiting` (`player.zs:3082`)
is machine-local.

---

## 3. The full surface

### 3.1 Input that is replicated: `UserCmd`

How built: read of `struct UserCmd` (`player.zs:2-11`) and `enum` of `BT_` in
`wadsrc/static/zscript/constants.zs:834-869` (`grep -n "BT_[A-Z0-9_]*\s*=" constants.zs`).

| ZScript | Line | Filled at | Synced |
|---|---|---|---|
| `PlayerInfo.cmd` (`UserCmd`) | `player.zs:3134` | copied from the net command each tic, `g_game.cpp:1397` | yes |
| `PlayerInfo.original_cmd` (readonly) | `player.zs:3135` | — | yes |
| `UserCmd.buttons` | `player.zs:4` | `g_game.cpp:767-797` | yes |
| `UserCmd.pitch` | `player.zs:5` | `g_game.cpp:849` (from `LocalViewPitch`; HMD pitch deltas enter at `hw_openxrdevice.cpp:731`) | yes |
| `UserCmd.yaw` | `player.zs:6` | `g_game.cpp:875` (HMD yaw deltas enter at `hw_openxrdevice.cpp:715`) | yes |
| `UserCmd.roll` | `player.zs:7` | never assigned by the local input code (search: `grep -rn "ucmd\.roll" src` finds only the averaging in `d_net.cpp:1059-1077` and a reader at `src/playsim/p_things.cpp:567`) | yes, always 0 |
| `UserCmd.forwardmove`, `sidemove`, `upmove` | `player.zs:8-10` | `g_game.cpp:873-876` | yes |

Buttons (all in `constants.zs`): `BT_ATTACK` `:834`, `BT_USE` `:835`, `BT_JUMP` `:836`, `BT_CROUCH` `:837`,
`BT_TURN180` `:838`, `BT_ALTATTACK` `:839`, `BT_RELOAD` `:840`, `BT_ZOOM` `:841`, `BT_SPEED` `:844`,
`BT_STRAFE` `:845`, `BT_MOVERIGHT` `:847`, `BT_MOVELEFT` `:848`, `BT_BACK` `:849`, `BT_FORWARD` `:850`,
`BT_RIGHT` `:851`, `BT_LEFT` `:852`, `BT_LOOKUP` `:853`, `BT_LOOKDOWN` `:854`, `BT_MOVEUP` `:855`,
`BT_MOVEDOWN` `:856`, `BT_SHOWSCORES` (= 0) `:857`, `BT_USER1`..`BT_USER4` `:859-862`, `BT_RUN` `:864`,
`BT_OFFHANDATTACK` `:866`, `BT_OFFHANDALTATTACK` `:867`, `BT_OFFHANDRELOAD` `:868`, `BT_MAINHANDRELOAD`
`:869`.

The head's **orientation** therefore reaches every machine (as the pawn's yaw and pitch). The head's
**position** and both hands do not (§7).

### 3.2 Every `DEM_` command

How built: `/home/claude/work/q22/demtab.py` reads `enum EDemoCommand` (`src/d_protocol.h:90-168`), the
`case` labels inside `Net_DoCommand` (`d_net.cpp:2213-2802`) and `Net_SkipCommand` (`d_net.cpp:2826-2980`),
and greps `Net_WriteInt8(DEM_...)` / `WriteInt8(DEM_...)` over `src/`. "Payload" is the enum's own comment.
"none" in a column means no such `case` exists.

| # | Command | Enum (`d_protocol.h`) | Handler (`d_net.cpp`) | Skip (`d_net.cpp`) | Payload (enum comment) | Written at |
|---|---|---|---|---|---|---|
| 0 | `DEM_BAD` | `:92` | none | none | bad command | none found |
| 1 | `DEM_USERCMD` | `:93` | none (read by `ReadTicCmd`, `d_protocol.cpp:454-491`) | none | player movement | `src/d_protocol.cpp:375, :388` |
| 2 | `DEM_EMPTYUSERCMD` | `:94` | none (same) | none | same as an unchanged usercmd | `src/d_protocol.cpp:392` |
| 3 | `DEM_UNDONE2` | `:95` | none | none | unused | none found |
| 4 | `DEM_MUSICCHANGE` | `:96` | `:2254` | `:2867` | name of new music | none found |
| 5 | `DEM_PRINT` | `:97` | `:2258` | `:2868` | string to console | none found |
| 6 | `DEM_CENTERPRINT` | `:98` | `:2262` | `:2869` | string to screen centre | none found |
| 7 | `DEM_STOP` | `:99` | none (demo reader, `g_game.cpp:2676`) | none | end of demo | `src/g_game.cpp:3215` |
| 8 | `DEM_UINFCHANGED` | `:100` | `:2266` | `:2870` | user info changed | `src/d_netinfo.cpp:574` |
| 9 | `DEM_SINFCHANGED` | `:101` | `:2270` | `:2912` | server info changed | `src/d_netinfo.cpp:668` |
| 10 | `DEM_GENERICCHEAT` | `:102` | `:2311` | `:2899` | byte: cheat | `src/console/c_cmds.cpp:123` and 24 more in that file; `src/playsim/bots/b_bot.cpp:231`; `src/playsim/p_interaction.cpp:2017, :2026`; `src/st_stuff.cpp:442` |
| 11 | `DEM_GIVECHEAT` | `:103` | `:2278` | `:2841` | string item, quantity | `src/console/c_cmds.cpp:450` |
| 12 | `DEM_SAY` | `:104` | `:2221` | `:2833` | byte target, string | `src/ct_chat.cpp:378` |
| 13 | `DEM_DROPPLAYER` | `:105` | none (demo reader only, `g_game.cpp:2689`) | `:2900` | "not implemented", a byte | none found (the write is commented out, `d_net.cpp:764`) |
| 14 | `DEM_CHANGEMAP` | `:106` | `:2318` | `:2871` | map name | `src/console/c_cmds.cpp:394` |
| 15 | `DEM_SUICIDE` | `:107` | `:2327` | none | — | `src/playsim/p_interaction.cpp:2042` |
| 16 | `DEM_ADDBOT` | `:108` | `:2331` | `:2837` | botshift, userinfo, skill | `src/playsim/bots/b_game.cpp:299` |
| 17 | `DEM_KILLBOTS` | `:109` | `:2335` | none | — | `src/playsim/bots/b_bot.cpp:217` |
| 18 | `DEM_INVUSEALL` | `:110` | `:2344` | none | — | `src/g_game.cpp:901` |
| 19 | `DEM_INVUSE` | `:111` | `:2362` | `:2888` | 4 bytes: item ID | `src/g_game.cpp:906` |
| 20 | `DEM_PAUSE` | `:112` | `:2493` | none | — | `src/g_game.cpp:889` |
| 21 | `DEM_SAVEGAME` | `:113` | `:2509` | `:2906` | filename, description | `src/g_game.cpp:894` |
| 22-25 | `DEM_UNDONE3`..`6` | `:114-117` | none | none | unused | none found |
| 26 | `DEM_SUMMON` | `:118` | `:2393` | `:2872` | string: class | via `SummonActor`, `src/gamedata/info.cpp:811` |
| 27 | `DEM_FOV` | `:119` | `:2544` | `:2889` | float: FOV for all | `src/d_main.cpp:449` |
| 28 | `DEM_MYFOV` | `:120` | `:2565` | `:2890` | float: FOV for sender | `src/playsim/p_user.cpp:510, :520` |
| 29 | `DEM_CHANGEMAP2` | `:121` | `:2315` | `:2864` | byte position, map name | `src/console/c_cmds.cpp:389` |
| 30-31 | `DEM_UNDONE7`, `8` | `:122-123` | none | none | unused | none found |
| 32 | `DEM_RUNSCRIPT` | `:124` | `:2569` | `:2936` | script number, arg count, args | `src/console/c_cmds.cpp:517` |
| 33 | `DEM_SINFCHANGEDXOR` | `:125` | `:2274` | `:2911` | one bit of a server cvar | `src/d_netinfo.cpp:699` |
| 34 | `DEM_INVDROP` | `:126` | `:2363` | `:2895` | 4 bytes: item ID | `src/g_game.cpp:912` |
| 35 | `DEM_WARPCHEAT` | `:127` | `:2301` | `:2884` | x, y | `src/console/c_cmds.cpp:643` |
| 36 | `DEM_CENTERVIEW` | `:128` | `:2340` | none | — | `src/d_main.cpp:442, :2781`; `src/g_game.cpp:391` |
| 37 | `DEM_SUMMONFRIEND` | `:129` | `:2394` | `:2873` | string: class | `info.cpp:816` |
| 38 | `DEM_SPRAY` | `:130` | `:2483` | `:2877` | string: decal | `src/g_dumpinfo.cpp:132` |
| 39 | `DEM_CROUCH` | `:131` | `:2609` | none | — | `src/g_game.cpp:396` |
| 40 | `DEM_RUNSCRIPT2` | `:132` | `:2570` | `:2937` | as 32, always runs | `src/console/c_cmds.cpp:522` |
| 41 | `DEM_CHECKAUTOSAVE` | `:133` | `:2525` | none | — | `src/g_level.cpp:1331`; `src/playsim/p_lnspec.cpp:3187` |
| 42 | `DEM_DOAUTOSAVE` | `:134` | `:2540` | none | — | `src/d_net.cpp:2537` |
| 43 | `DEM_MORPHEX` | `:135` | `:2621` | `:2878` | string: class | `src/console/c_cmds.cpp:227` |
| 44 | `DEM_SUMMONFOE` | `:136` | `:2395` | `:2874` | string: class | `info.cpp:826` |
| 45-46 | `DEM_UNDONE9`, `10` | `:137-138` | none | none | unused | none found |
| 47 | `DEM_TAKECHEAT` | `:139` | `:2290` | `:2842` | string item, quantity | `src/console/c_cmds.cpp:463` |
| 48 | `DEM_ADDCONTROLLER` | `:140` | `:2632` | `:2901` | byte: player | `src/d_net.cpp:3073` |
| 49 | `DEM_DELCONTROLLER` | `:141` | `:2642` | `:2902` | byte: player | `src/d_net.cpp:3075` |
| 50 | `DEM_KILLCLASSCHEAT` | `:142` | `:2652` | `:2879` | string: class | `src/playsim/p_interaction.cpp:2031` |
| 51 | `DEM_UNDONE11` | `:143` | none | none | unused | none found |
| 52 | `DEM_SUMMON2` | `:144` | `:2397` | `:2859` | class, angle offset | `info.cpp:811` |
| 53 | `DEM_SUMMONFRIEND2` | `:145` | `:2398` | `:2860` | — | `info.cpp:816, :821` |
| 54 | `DEM_SUMMONFOE2` | `:146` | `:2399` | `:2861` | — | `info.cpp:826` |
| 55 | `DEM_ADDSLOTDEFAULT` | `:147` | `:2737` | `:2966` | — | `src/gamedata/a_weapons.cpp:732` |
| 56 | `DEM_ADDSLOT` | `:148` | `:2729` | `:2965` | — | `src/gamedata/a_weapons.cpp:656` |
| 57 | `DEM_SETSLOT` | `:149` | `:2703` | `:2954` | — | `src/gamedata/a_weapons.cpp:459, :605` |
| 58 | `DEM_SUMMONMBF` | `:150` | `:2396` | `:2875` | — | `info.cpp:821` |
| 59 | `DEM_CONVREPLY` | `:151` | `:2697` | `:2950` | dialogue node, reply | `src/p_conversation.cpp:289` |
| 60 | `DEM_CONVCLOSE` | `:152` | `:2698` | none | — | `src/p_conversation.cpp:285` |
| 61 | `DEM_CONVNULL` | `:153` | `:2699` | none | — | `src/p_conversation.cpp:281` |
| 62 | `DEM_RUNSPECIAL` | `:154` | `:2588` | `:2946` | special, arg count, args | `src/console/c_cmds.cpp:607` |
| 63 | `DEM_SETPITCHLIMIT` | `:155` | `:2745` | `:2970` | up limit, down limit | `src/playsim/p_user.cpp:686` |
| 64 | `DEM_ADVANCEINTER` | `:156` | **none** | **none** | advance intermission | none found |
| 65 | `DEM_RUNNAMEDSCRIPT` | `:157` | `:2579` | `:2941` | name, arg count + always flag, args | `src/console/c_cmds.cpp:561` |
| 66 | `DEM_REVERTCAMERA` | `:158` | `:2750` | none | — | `src/g_game.cpp:1024` |
| 67 | `DEM_SETSLOTPNUM` | `:159` | `:2704` | `:2955` | player, then as 57 | `src/gamedata/a_weapons.cpp:463` |
| 68 | `DEM_REMOVE` | `:160` | `:2675` | `:2876` | string: class | `src/playsim/p_interaction.cpp:2054` |
| 69 | `DEM_FINISHGAME` | `:161` | `:2754` | none | — | `src/gamedata/statistics.cpp:610` |
| 70 | **`DEM_NETEVENT`** | `:162` | `:2759` | `:2850` | name, arg count, 4-byte args | `src/events.cpp:386` |
| 71 | `DEM_MDK` | `:163` | `:2488` | `:2880` | string: damage type | `src/m_cheat.cpp:682` |
| 72 | `DEM_SETINV` | `:164` | `:2295` | `:2846` | item, amount, flag | `src/console/c_cmds.cpp:476` |
| 73 | `DEM_ENDSCREENJOB` | `:165` | `:2771` | none | — | `src/g_game.cpp:1461` |
| 74 | **`DEM_ZSC_CMD`** | `:166` | `:2775` | `:2854` | command name, 16-bit byte size, bytes | `src/events.cpp:442, :500` |
| 75 | `DEM_CHANGESKILL` | `:167` | `:2793` | `:2891` | int: skill | `src/console/c_cmds.cpp:434` |

An unknown command is fatal: `I_Error("Unknown net command: %d")` (`d_net.cpp:2797-2799`).
`DEM_ADVANCEINTER` has no handler, so it would hit that line; nothing in the tree writes it.

**None of the 76 carries a position, an angle or a pose for a hand or a head.** The only two a mod can
write payload into are 70 and 74 (§6.1), plus the cvar pair 8 and 9 (§6.2).

### 3.3 Hooks: which side they run on

How built: read of `class StaticEventHandler` (`wadsrc/static/zscript/events.zs:147-220`) and the class
headers named below.

| Runs identically on every machine (play) | Line |
|---|---|
| `Thinker` and everything derived, including `Actor`, `Inventory`, `PlayerPawn` | `wadsrc/static/zscript/doombase.zs:149`; `wadsrc/static/zscript/actors/actor.zs:77` |
| `struct PlayerInfo` | `player.zs:3040` |
| `StaticEventHandler` is a `play` class | `events.zs:147` |
| `WorldLoaded`, `WorldUnloaded`, `WorldThingSpawned`, `WorldThingDied`, `WorldThingGround`, `WorldThingRevived`, `WorldThingDamaged`, `WorldThingDestroyed` | `events.zs:160-167` |
| `WorldHitscanPreFired`, `WorldRailgunPreFired`, `WorldRailgunFired`, `WorldHitscanFired` | `events.zs:168-171` |
| `WorldLinePreActivated`, `WorldLineActivated`, `WorldSectorDamaged`, `WorldLineDamaged`, `WorldLightning`, `WorldTick` | `events.zs:172-177` |
| `PlayerEntered`, `PlayerSpawned`, `PlayerRespawning`, `PlayerRespawned`, `PlayerDied`, `PlayerDisconnected` | `events.zs:185-190` |
| `NetworkProcess`, `NetworkCommandProcess` | `events.zs:201-202` |
| `CheckReplacement`, `CheckReplacee`, `NewGame` | `events.zs:205-209` |
| `struct WorldEvent`, `struct PlayerEvent`, `struct NetworkCommand` | `events.zs:69`, `:112`, `:11` |

| Runs on one machine only (ui), at that machine's frame rate or local tic | Line |
|---|---|
| `RenderOverlay`, `RenderUnderlay` | `events.zs:181-182` |
| `UiProcess`, `InputProcess`, `UiTick`, `PostUiTick` | `events.zs:193-196` |
| `ConsoleProcess`, `InterfaceProcess` | `events.zs:199-200` |
| `struct RenderEvent` | `events.zs:59` |
| `Menu` and all menus | `wadsrc/static/zscript/engine/ui/menu/menu.zs:96` |
| `StatusBarCore`, `BaseStatusBar`, `HUDMessageBase` | `wadsrc/static/zscript/engine/ui/statusbar/statusbarcore.zs:7`; `wadsrc/static/zscript/ui/statusbar/statusbar.zs:105`, `:98` |
| `ScreenJob` (intermission, cutscenes) | `wadsrc/static/zscript/engine/screenjob.zs:2` |
| The renderer, sound playback, haptics | not script; none of it feeds the checksum (`g_game.cpp:1416-1418`) |

`UiTick` runs once per `G_Ticker` (`g_game.cpp:1429`), after the net commands and before `P_Ticker`. In a
single-player game a menu or console pauses `P_Ticker` (`p_tick.cpp:57-73`); in a netgame it does not
(`p_tick.cpp:59`, the `!netgame` term), so the world keeps running under an open menu.

### 3.4 The network event API

How built: read of `events.zs:1-57`, `:121-131`, `:222-229`.

| ZScript | Line | Scope | Notes |
|---|---|---|---|
| `EventHandler.SendNetworkEvent(String name, int arg1=0, int arg2=0, int arg3=0)` | `events.zs:225` | clearscope | `DEM_NETEVENT`; exactly 3 int32 (`events.cpp:381-395`) |
| `EventHandler.SendNetworkCommand(Name cmd, ...)` | `events.zs:226` | clearscope, `version "4.12"` | `DEM_ZSC_CMD`; tag/value pairs (`events.cpp:397-493`) |
| `EventHandler.SendNetworkBuffer(Name cmd, NetworkBuffer buffer)` | `events.zs:227` | clearscope, `version "4.12"` | `DEM_ZSC_CMD` (`events.cpp:495-539`) |
| `EventHandler.SendInterfaceEvent(int playerNum, string name, int arg1=0, int arg2=0, int arg3=0)` | `events.zs:228` | clearscope | **not networked**: runs `InterfaceProcess` at once, only where `playerNum == consoleplayer` (`events.cpp:1672-1685`) |
| `StaticEventHandler.NetworkProcess(ConsoleEvent e)` | `events.zs:201` | play | receives `DEM_NETEVENT` |
| `StaticEventHandler.NetworkCommandProcess(NetworkCommand cmd)` | `events.zs:202` | play, `version "4.12"` | receives `DEM_ZSC_CMD` |
| `StaticEventHandler.InterfaceProcess(ConsoleEvent e)` | `events.zs:200` | ui | receives `SendInterfaceEvent` and the `interfaceevent` CCMD |
| `StaticEventHandler.ConsoleProcess(ConsoleEvent e)` | `events.zs:199` | ui | receives the `event` CCMD (local) |
| `ConsoleEvent.Player`, `.Name`, `.Args[3]`, `.IsManual` | `events.zs:125-130` | — | `Player` is the sender; -1 for ui events |
| `ENetCmd`: `NET_INT8`, `NET_INT16`, `NET_INT`, `NET_FLOAT`, `NET_DOUBLE`, `NET_STRING` | `events.zs:1-9` | — | tags for `SendNetworkCommand` |
| `NetworkCommand.Player`, `.Command` | `events.zs:13-14` | play | |
| `NetworkCommand.ReadInt8/ReadInt16/ReadInt/ReadFloat/ReadDouble/ReadString/EndOfStream` | `events.zs:16-22` | play | |
| `NetworkCommand.ReadName/ReadMapUnit/ReadAngle/ReadVector2/ReadVector3/ReadVector4/ReadQuat/ReadIntArray/ReadDoubleArray/ReadStringArray` | `events.zs:25-34` | play | |
| `class NetworkBuffer` | `events.zs:37` | no scope keyword (usable from ui and play) | |
| `NetworkBuffer.AddInt8/AddInt16/AddInt/AddFloat/AddDouble/AddString` | `events.zs:39-44` | | |
| `NetworkBuffer.AddName/AddMapUnit/AddAngle/AddVector2/AddVector3/AddVector4/AddQuat/AddIntArray/AddDoubleArray/AddStringArray` | `events.zs:47-56` | | |
| CCMD `netevent <name> [a1] [a2] [a3]` | `events.cpp:2433-2456` | console / key binding | sends `DEM_NETEVENT` with `IsManual = true` |
| CCMD `event`, `interfaceevent` | `events.cpp:2414-2431`, `:2395-2412` | console | local only |

### 3.5 Random number functions

How built: the `NAME_` switch in `FxFunctionCall` (`src/common/scripting/backend/codegen.cpp:8300-8337`,
`:8587-8643`), the DECORATE switch (`src/scripting/decorate/thingdef_exp.cpp:492-504`) and the names at
`src/common/engine/namedef.h:38-50`.

| Function | Name | RNG list | Default RNG when no `[name]` |
|---|---|---|---|
| `random[name](min, max)`; `random()` = 0..255 | `namedef.h:38`; `codegen.cpp:8603-8615` | play | `pr_exrandom` (`"EX_Random"`, `src/common/engine/m_random.cpp:114`; `codegen.cpp:8307`) |
| `frandom[name](min, max)` | `namedef.h:39`; `codegen.cpp:8617-8624` | play | same |
| `random2[name](mask)` | `namedef.h:40`; `codegen.cpp:8636-8643` | play | same |
| `randompick[name](a, b, ...)` | `namedef.h:41`; `codegen.cpp:8626-8634` | play | same |
| `frandompick[name](a, b, ...)` | `namedef.h:42`; `codegen.cpp:8626-8634` | play | same |
| `SetRandomSeed[name](seed)` | `namedef.h:43`; `codegen.cpp:8587-8593` | play | same |
| `crandom[name](min, max)` | `namedef.h:44`; `codegen.cpp:8604` | **client** | `M_Random` (`m_random.cpp:118`; `codegen.cpp:8307`) |
| `cfrandom[name](min, max)` | `namedef.h:45`; `codegen.cpp:8618` | client | same |
| `crandom2[name](mask)` | `namedef.h:46`; `codegen.cpp:8637` | client | same |
| `crandompick[name](...)` | `namedef.h:47`; `codegen.cpp:8628` | client | same |
| `cfrandompick[name](...)` | `namedef.h:48`; `codegen.cpp:8629` | client | same |
| `CSetRandomSeed[name](seed)` | `namedef.h:49`; `codegen.cpp:8595-8601` | client | same |

The six base forms are documented as `clearscope` intrinsics (`wadsrc/static/zscript/engine/base.zs:804-809`).
The six `C` forms have no line of their own there; the comment above says a `C` prefix selects the client-side
RNG (`base.zs:799-803`). The compiler puts no scope check on any of the twelve: none of the RNG `Resolve` functions builds a scope barrier
(`codegen.cpp:6194-6206`, `:6302`, `:6509`, `:6588`).

### 3.6 Every play-readable value that is machine-local

How built: the globals come from `grep -rn "DEFINE_GLOBAL" src` matched against their ZScript declarations
(`base.zs:194-238`, `doombase.zs:1-25`); the rest from reading the natives they call. "Local" means two
machines in the same netgame can hold different values at the same tic. Reading any of these in play
scope and letting the result change the world is a desync.

| Value | ZScript declaration | Why it is local |
|---|---|---|
| `consoleplayer` | `base.zs:234` (readonly, no scope) | set from the node's own slot, `d_net.cpp:1726` |
| `players[consoleplayer]`, `players[consoleplayer].mo` | `doombase.zs:22` | a different player on each machine |
| `Actor.CheckLocalView()` | `actor.zs:730` | compares with the console player and its camera, `p_mobj.cpp:999-1020` |
| `PlayerInfo.camera` | `player.zs:3110` | `spynext`/`spyprev`/`spycancel` write `players[consoleplayer].camera` directly, with no `DEM_` command (`g_game.cpp:1057`). Only the revert from a non-player camera is networked (`g_game.cpp:1020-1026`, `d_net.cpp:2750-2752`) |
| `PlayerPawn.InvSel`, `InvFirst` | `player.zs:27-28` (`clearscope` fields) | written by the ui functions `InvNext`/`InvPrev` (`wadsrc/static/zscript/actors/player/player_inventory.zs:63-83`) called from local CCMDs (`g_game.cpp:496-518`) |
| `PlayerInfo.inventorytics` | `player.zs:3066` (`clearscope`) | written by the same ui functions (`player_inventory.zs:81`) and the local `invuse` CCMD (`g_game.cpp:525-532`) |
| `PlayerInfo.inconsistent` | `player.zs:3081` | each machine's own comparison, `g_game.cpp:1410-1413` |
| `PlayerInfo.waiting` | `player.zs:3082` | each machine's own stall detection, `d_net.cpp:2060-2071` |
| `PlayerInfo.PlayInVR` | `player.zs:3136` | §7 |
| `Actor.AttackPos`, `AttackAngle`, `AttackPitch`, `AttackRoll`, `OffhandPos`, `OffhandAngle`, `OffhandPitch`, `OffhandRoll`, `HmdPosition`, `OverrideAttackPosDir`, `AttackDir()`, `OffhandDir()` | `actor.zs:268-277`, `:858-859` | §7 |
| `PlayerInfo.crouching`, `crouchfactor` (when the user plays with real crouching) | `player.zs:3116`, `:3126` | the renderer writes both when `vr_crouch_use_button` is off (`hw_openxrdevice.cpp:574-578`, `gl_openvr.cpp:2516-2517`) |
| Any cvar that is not `server` and not `user`, read by name | — | `FxIdentifier` accepts every cvar except userinfo ones (`codegen.cpp:6839-6848`); such cvars are never sent (§3.7) |
| `CVar.FindCVar(name)` on a `user` cvar | `base.zs:696` | returns this machine's own cvar object (`src/common/scripting/interface/vmnatives.cpp:1070-1075`), not the per-player copy |
| `CVar.FindCVar(name)` / `CVar.GetCVar(name)` on a `nosave` or engine-local cvar | `base.zs:696`, `doombase.zs:82` | same object as by-name access |
| `Actor.GetCVar(string)`, `GetCVarString(string)` on a non-user, non-server cvar | `actor.zs:948-949` | `p_actionfunctions.cpp:394-442` |
| `Screen.GetWidth()`, `GetHeight()`, `GetTextScreenSize()`, `GetAspectRatio()`, `GetClipRect()`, `GetViewWindow()` | `base.zs:554-556`, `:569`, `:572-573` (`struct Screen` has no scope keyword, `base.zs:551`) | the local framebuffer (`src/common/rendering/v_framebuffer.cpp:302-308`, `src/common/rendering/v_video.cpp:421`) |
| `CleanXFac`, `CleanYFac`, `CleanWidth`, `CleanHeight` and the `_1` set | `base.zs:217-224` | derived from the local screen (`v_video.cpp:474-481`) |
| `MSTime()`, `MSTimeF()` | `base.zs:779-780` | wall clock (`src/common/objects/dobject.cpp:659-667`) |
| `System.GetTimeFrac()` | `base.zs:246` | fraction of the local frame within the tic (`vmnatives.cpp:1280-1283`) |
| `System.SoundEnabled()`, `System.MusicEnabled()` | `base.zs:244-245` | local audio state (`vmnatives.cpp:1265-1270`) |
| `Actor.IsActorPlayingSound(channel, snd)` | `actor.zs:1209` (`clearscope`) | asks the local sound engine (`src/scripting/vmthunks_actors.cpp:285-296`) |
| `musplaying` | `base.zs:230` | local music state |
| `StringTable.Localize(...)` | `base.zs:851` | result depends on the local `language` cvar (`src/common/scripting/interface/stringformat.cpp:284-296`; cvar at `src/common/engine/i_interface.cpp:39`) |
| `Level.LevelName` | `doombase.zs:434` | looked up through the local string table (`src/g_level.cpp:1876`, `src/gamedata/g_mapinfo.cpp:336-343`) |
| `Level.FormatMapName(color)` | `doombase.zs:498` | reads local cvars `am_showmaplabel`, `am_showlevelname` (`src/scripting/vmthunks.cpp:2301-2306`) |
| `gametic` | `doombase.zs:14` | equal across machines inside one live netgame, but zeroed only at `Net_ClearBuffers` (`d_net.cpp:369`) and never saved (search: no `gametic` in `src/p_saveg.cpp`). It differs after a load. Use `Level.time` / `Level.maptime` / `Level.totaltime` (`doombase.zs:425-427`), which are saved (`g_game.cpp:2578`, `src/p_saveg.cpp:977-978`) |
| `demoplayback` | `base.zs:227` | true on the machine playing a demo, false when it was recorded |
| `gamestate`, `gameaction`, `paused` | `base.zs:204-205`, `:236` | engine state of this process; `paused` is set through `DEM_PAUSE` (`d_net.cpp:2493-2507`) but the engine also uses a local negative value when the window loses focus (comment at `g_game.cpp:1388-1390`) |
| `LocalViewPitch` | `doombase.zs:19` | the local, not yet sent, pitch input (`g_game.cpp:849`) |
| `Bindings`, `AutomapBindings`, `DoubleBindings` | `base.zs:199-201` | local key map |
| `NotifyFontScale`, `generic_ui`, `menuDelegate` | `base.zs:235`, `:231`, `:233` | local UI state |
| ACS `GetScreenWidth`, `GetScreenHeight` | — | `p_acs.cpp:9851-9857` |
| ACS `GetCVar` on a non-user, non-server cvar | — | `p_acs.cpp:9894-9897` |

Values the compiler already keeps away from play scope, because they are declared `ui`: `netgame`
(`base.zs:203`), `menuactive` (`base.zs:225`), `BackbuttonTime`/`BackbuttonAlpha` (`base.zs:228-229`),
`ConsoleState` (`base.zs:237`), `automapactive` and `viewactive` (`doombase.zs:11-12`), `StatusBar`
(`doombase.zs:16`), `SystemTime.Now()` (`base.zs:755`), `Level.GetAutomapPosition()` (`doombase.zs:496`).
Reading one of these from play is a compile error by `scopebarrier.cpp:180-184`. Note that play code
can read `multiplayer` (`base.zs:198`) but not `netgame`.

Values that look local but are synced: `multiplayer` (`base.zs:198`), `playeringame[]` (`doombase.zs:23`),
`Net_Arbitrator` (`doombase.zs:15`; changed in step when the arbitrator leaves, `d_net.cpp:733-746`),
`PlayerInfo.settings_controller` (`player.zs:3115`; changed by `DEM_ADDCONTROLLER`/`DEM_DELCONTROLLER`,
`d_net.cpp:2632-2650`), `PlayerInfo.DesiredFOV` (`player.zs:3051`; `DEM_FOV`/`DEM_MYFOV`,
`d_net.cpp:2544-2567`), every `PlayerInfo.Get*()` userinfo getter (`player.zs:3149-3168`).

`Level.PlayerInGame` is not exposed to ZScript (search: `grep -rn -i "PlayerInGame" wadsrc/static/zscript`
finds only the `playeringame[]` global and its uses). Use `playeringame[i]`.

### 3.7 CVar classes

CVARINFO keywords (`src/d_main.cpp:1671-1830`): `server` `:1694`, `user` `:1698`, `noarchive` `:1702`,
`cheat` `:1706`, `latch` `:1710`, `nosave` `:1714`, `handlerClass(...)` `:1718`. Exactly one of `server`,
`user`, `nosave` is required (`:1744-1748`); `nosave` clears the other two (`:1735-1739`).

| Class | Flag | Who holds the value | Sent | Play-safe read |
|---|---|---|---|---|
| `server` | `CVAR_SERVERINFO` (`src/common/console/c_cvars.h:55`) | one value for the game | at the handshake (`d_net.cpp:1568`), then `DEM_SINFCHANGED` (`d_netinfo.cpp:654-680`); saved in savegames (`g_game.cpp:2572`) and demos (`g_game.cpp:2830`) | by name, or `CVar.FindCVar` |
| `user` | `CVAR_USERINFO` (`c_cvars.h:54`) | one value per player, in `players[i].userinfo` | at the handshake (`d_net.cpp:1529-1535`), then `DEM_UINFCHANGED` (`d_netinfo.cpp:545-575`, applied at `d_net.cpp:2266-2268`) | **only** `CVar.GetCVar(name, players[i])` (`doombase.zs:82`; `vmthunks.cpp:2642-2648` → `c_cvars.cpp:1455-1471` → `g_game.cpp:648-661`). By-name access is a compile error (`codegen.cpp:6841-6846`). With a null player it returns null (`g_game.cpp:650-653`) |
| `nosave` | `CVAR_CONFIG_ONLY` (`c_cvars.h:75`) | this machine | never | none. ui only |
| engine cvars without `CVAR_SERVERINFO`/`CVAR_USERINFO` | — | this machine | never | none. ui only |

Writes: `CVar.SetInt/SetFloat/SetString/ResetToDefault` work on mod cvars from any code and on engine
cvars only from menu code (`vmnatives.cpp:947-958`, `:981-991`, `:1014-1025`, `:1054-1067`). A write to a
`server` cvar is not applied at once: it is turned into `DEM_SINFCHANGED` and only on a machine whose
player is a settings controller (`c_cvars.cpp:301-304`, `d_netinfo.cpp:656-663`). A write to a `user` cvar
on its owner's machine is announced with `DEM_UINFCHANGED` (`d_netinfo.cpp:573-574`).

**All 41 engine `CVAR_SERVERINFO` cvars** (list: `grep -rn "CVAR_SERVERINFO" src --include=*.cpp`, kept to
lines that start with a `CVAR` macro): `sv_cheats` `src/console/c_cmds.cpp:78`, `sv_unlimited_pickup`
`c_cmds.cpp:79`, `fraglimit` `d_main.cpp:264`, `timelimit` `d_main.cpp:282`, `dmflags` `d_main.cpp:434`,
`dmflags2` `d_main.cpp:510`, `dmflags3` `d_main.cpp:583`, `compatflags` `d_main.cpp:604`, `compatflags2`
`d_main.cpp:612`, `net_ticbalance` `d_net.cpp:161`, `net_extratic` `d_net.cpp:162`, `var_pushers`
`src/g_cvars.cpp:49`, `alwaysapplydmflags` `g_cvars.cpp:52`, `var_friction` `g_cvars.cpp:55`,
`sv_corpsequeuesize` `g_cvars.cpp:85`, `teamdamage` `g_cvars.cpp:143`, `skill` (`gameskill`)
`g_game.cpp:123`, `deathmatch` `g_game.cpp:125`, `teamplay` `g_game.cpp:256`, `sv_alwaystally`
`g_level.cpp:180`, `infighting` `src/gamedata/d_dehacked.cpp:77`, `genblockmap`
`src/maploader/maploader.cpp:94`, `gennodes` `maploader.cpp:95`, `forcewater` `src/p_setup.cpp:750`,
`sv_dropstyle` `p_enemy.cpp:85`, `sv_damagefactormobj` `p_interaction.cpp:98`, `sv_damagefactorfriendly`
`p_interaction.cpp:99`, `sv_damagefactorplayer` `p_interaction.cpp:100`, `sv_ammofactor`
`p_interaction.cpp:101`, `sv_disableautohealth` `p_interaction.cpp:856`, `sv_smartaim`
`src/playsim/p_map.cpp:103`, `splashfactor` `p_map.cpp:6326`, `sv_gravity` `p_mobj.cpp:156`,
`sv_fastweapons` `src/playsim/p_pspr.cpp:96`, `sv_singleplayerrespawn` `p_user.cpp:103`, `sv_aircontrol`
`p_user.cpp:1072`, `sv_portal_recursions` `src/playsim/portal.cpp:42`, `r_radarclipper`
`src/rendering/r_utility.cpp:114`, `r_dithertransparency` `r_utility.cpp:115`, `maxviewpitch`
`r_utility.cpp:1240`, `wi_autoadvance` `src/wi_stuff.cpp:66`.

**All 18 engine `CVAR_USERINFO` cvars**: `autoaim`, `name`, `color`, `colorset`, `skin`, `team`, `gender`,
`neverswitchonpickup`, `movebob`, `fviewbob`, `stillbob`, `wbobspeed`, `wbobfire`, `playerclass`,
`classicflight`, `vertspread` (`d_netinfo.cpp:57-72`), `fov` (`p_user.cpp:140`), `wi_noautostartmap`
(`wi_stuff.cpp:65`).

**No VR cvar is in either list.** Every `vr_*` cvar is `CVAR_ARCHIVE | CVAR_GLOBALCONFIG` or flagless
(`hw_vrmodes.cpp:56-161`), as are `vr_recoil` (`src/playsim/p_actionfunctions.cpp:90`), `puristmode` and
`vanilla_melee_attack` (`g_game.cpp:132-133`) and `use_mode` (`p_map.cpp:105`).

### 3.8 Game rules a mod can read

See §11.

### 3.9 Player lifecycle hooks

See §9.

### 3.10 The VR fields

See §7.1.

---

## 4. The compiler-enforced scope rules, and their loopholes

**The rules** (`scopebarrier.cpp:155-209`):

| From → to | Read field | Write field | Call function |
|---|---|---|---|
| ui → play | **yes** | no (`:198-202`) | only `const` functions (`:204-208`; a `const` method is flagged read-only at `src/common/scripting/frontend/zcc_compile.cpp:2482`) |
| play → ui | no (`scopebarrier.cpp:180-184`) | no (`:186-196`) | no (`:186-196`) |
| either → plain data (no keyword) | yes | yes, it takes the caller's side (`scopebarrier.cpp:167`, `:174-178`) | yes |
| either → `clearscope` function | — | — | yes |

How a class gets its side: an explicit `ui` or `play` keyword, else the parent's side
(`zcc_compile.cpp:966-976`). A subclass cannot change it (`zcc_compile.cpp:972-975`). A function
inherits the class side unless it says `ui`, `play`, `clearscope` or `virtualscope`
(`zcc_compile.cpp:2483-2499`); an override always takes the side of the function it overrides
(`zcc_compile.cpp:2874-2875`) and may not name a different one (`zcc_compile.cpp:2859-2863`).
`virtualscope` calls on plain-data objects are checked at run time by `OP_SCOPE`
(`codegen.cpp:10113-10127`, `src/common/scripting/vm/vmexec.h:857-868`), which aborts the VM on a
mismatch (`scopebarrier.cpp:228-232`).

So the barrier guarantees one thing: **ui code cannot directly change play data, and play code cannot see
ui data.** It does not guarantee sync. The loopholes, each from the code:

1. **No `version` line means the file has no ui side.** A file with no `version` directive is parsed as 2.3
   (`src/common/scripting/frontend/zcc_parser.cpp:477`). Below 2.4 every class is forced to play
   (`zcc_compile.cpp:979-983`), every new function is play (`zcc_compile.cpp:2500-2503`) and every struct is
   play (`zcc_compile.cpp:772`, `:788-791`); the `ui`, `play` and `clearscope` keywords are ignored. The
   barrier itself is not switched off: the checks in `codegen.cpp` have no version test (search:
   `grep -n "MakeVersion(2, 4" src/common/scripting/backend/codegen.cpp` is empty), so such code still cannot
   read engine `ui` data. But it cannot separate its own ui code from its play code, and it cannot derive
   from any class declared `version("2.4")` or later (`zcc_compile.cpp:900-903`), which includes
   `StaticEventHandler` and `Menu` (`events.zs:147`, `menu.zs:96`). So a 2.3 file has no event handlers and
   no network events. Always declare a version of 2.4 or higher.
2. **Play may read anything that is not marked `ui`.** That is the whole of §3.6. This is the loophole
   that causes real desyncs.
3. **Plain-data objects are writable from both sides.** A class with no keyword whose parent is `Object`
   has no side; its fields take the side of whoever touches them (`scopebarrier.cpp:174-178`,
   `:198-202`). If play code creates such an object and ui code obtains the reference into a local
   variable, the ui code can write its fields and play code can read them. The write is blocked only when
   the access chain passes through a `play` field in the same expression (`sidelast`,
   `scopebarrier.cpp:167`, `:174-178`). By code reading; confirm with a compile test. Result: a ui-to-play
   channel that skips the network. Never use it in a mod that may be played in a netgame or recorded.
4. **Engine `clearscope` fields.** `PlayerPawn.InvSel`, `InvFirst` and `PlayerInfo.inventorytics` are
   `clearscope`, written by ui code, readable by play (§3.6). A mod cannot declare such fields: the
   keyword is rejected on fields outside the engine's own file (`zcc_compile.cpp:1501-1512`).
5. **CVars cross the barrier.** ui code may set a `nosave` cvar (`vmnatives.cpp:947-958`) and play code may
   read it by name (`codegen.cpp:6839-6848`). Local value, play read: desync.
6. **The RNG intrinsics are `clearscope`.** ui code can call `random[x]()` and advance a play RNG (§5).
7. **`Actor.IsActorPlayingSound` and friends are `clearscope` and local** (§3.6). Reading them in play is
   legal and wrong.
8. **`SendInterfaceEvent` is the legal play-to-ui door**, and it filters on `consoleplayer` for you
   (`events.cpp:1681-1682`). Prefer it to hand-written `if (n == consoleplayer)` checks.

What play code may do with `consoleplayer`: choose **presentation** only. The stock code does exactly
that: a pickup message for the console player (`wadsrc/static/zscript/actors/inventory/inventory.zs:301`),
local-only hiding of a picked-up item (`inventory.zs:1122`), clearing the local view-pitch input when a view centring ends (`player.zs:1501`).

---

## 5. Random numbers

**How an RNG is found.** `random[Name]` resolves at compile time through
`FRandom::StaticFindRNG(name, client)` (`codegen.cpp:8319`, `:8328`), which hashes the name and finds or
creates an RNG in one of two lists, play (`RNGList`) or client (`CRNGList`)
(`m_random.cpp:426-452`). The two lists are separate name spaces (`m_random.cpp:161`, `:225`).

**Seeding.** Each RNG is seeded from the global `rngseed` and its own name hash (`m_random.cpp:327-333`).
`rngseed` comes from the host in a netgame (`d_net.cpp:1567`, `:1499`), from the demo header on playback
(`g_game.cpp:2958`), and is bumped by one for each new single-player game (`g_level.cpp:615-620`). All
RNGs in both lists are re-seeded at each new game (`g_level.cpp:621`, `m_random.cpp:305-317`).

**Which are synced.** Every play RNG is deterministic given the same seed and the same sequence of
calls, so it is the same on all machines as long as only play code, run on all machines, calls it. Only
four engine RNGs are in the checksum (§2.4), so a wrong call on a mod RNG is not reported by itself.

**Which are saved.** Named play RNGs are written to the savegame (`m_random.cpp:343-369`, called at
`g_game.cpp:2586`) and restored (`m_random.cpp:378-415`, `g_game.cpp:2299`). The loop walks `RNGList`
only, so **client RNGs are not saved**. Nameless RNGs are not saved either (`m_random.cpp:180-183`,
`:353-354`).

**Prediction.** `P_PredictPlayer` backs up and restores the play list (`p_user.cpp:1505`, `:1646`;
`m_random.cpp:456-470`). The client list is not backed up, which is what `base.zs:801-803` means by
"isn't backed up while predicting".

**What ui code must use.** `crandom`, `cfrandom`, `crandom2`, `crandompick`, `cfrandompick` (§3.5). A
`random[...]` or `frandom[...]` call in `RenderOverlay`, a status bar, a menu or `UiTick` runs a
different number of times on each machine and shifts a play RNG.

**`SetRandomSeed[name](seed)`** re-initialises one RNG (`codegen.cpp:6602-6614`). In play scope with a
synced seed it is safe. Seeding from `MSTime()`, `gametic` after a load, or a local cvar is not.

**DECORATE.** `random`, `frandom`, `random2`, `randompick`, `frandompick` and the `c` forms are parsed
there too (`thingdef_exp.cpp:492-504`). One slip in this source: the float test for the pick form checks
`NAME_FRandomPick` only (`thingdef_exp.cpp:606`), so DECORATE `cfrandompick` is built as an integer pick.

**ACS.** `Random` uses `pr_acs` (`p_acs.cpp:3595`), which is one of the four checked seeds.

```
// play scope: same on every machine
int roll = random[RSLoot](0, 99);

// ui scope (HUD sparkle, menu shuffle): never touches the playsim
int jitter = crandom[RSHud](-2, 2);
```

---

## 6. The legal ways to get a local decision into the playsim

### 6.1 Network events

**What they do.** A ui (or any) call queues a `DEM_` command in the local special stream. Every machine,
the sender included, runs the matching play hook when that tic is executed, with the sender's player
number (§2.3). The hook runs before `P_PlayerThink` of the same tic (`g_game.cpp:1381` is before
`:1436`).

**Limits, with lines.**

| Limit | Where |
|---|---|
| `SendNetworkEvent`: a name and exactly three `int` (the count byte is the constant 3) | `events.cpp:386-392`; decoded at `d_net.cpp:2759-2768` |
| All three senders return false and send nothing unless `gamestate` is `GS_LEVEL` or `GS_TITLELEVEL` | `events.cpp:383-384`, `:399-400`, `:497-498` |
| The `netevent` CCMD is refused outside `GS_LEVEL` | `events.cpp:2435-2439` |
| `DEM_ZSC_CMD` payload length is written as a signed 16-bit value and read back through `ReadInt16` | `events.cpp:444`, `:502`; `d_net.cpp:2778`; `d_protocol.h:252`. More than 32767 bytes cannot be represented |
| The special stream of a tic is copied into the packet with no bounds check; the packet buffer is 14000 bytes | `d_net.cpp:1279-1283`; `i_net.h:23`, `:84` |
| A packet may carry up to `BACKUPTICS` tics of one player, and in packet-server mode several players | `d_net.cpp:1186-1188`, `:1244-1259` |
| A received command with an unknown id is a fatal error | `d_net.cpp:2797-2799` |

Keep the per-tic payload to tens of bytes, low hundreds at most. The melee deep dive (Part One §7.2) has
the byte arithmetic for a pose packet.

**Timing.** The command runs no earlier than the next tic the sender builds, plus the network delay. It is
never "this frame".

**Trust.** `e.Player` / `cmd.Player` is the sender. `e.IsManual` is true when a human typed `netevent`
(`events.cpp:2454`). Any player can type `netevent rs_anything 1 2 3`, so validate arguments and check
that the sender is allowed to do what the event asks.

**Minimal example.**

```
version "4.12"

class RSNetHandler : EventHandler
{
    int RSGrabState[MAXPLAYERS];                       // play data: same on every machine

    override void UiTick()                             // ui, local, once per tic
    {
        if (RSWantsGrab())                             // some local ui decision
            EventHandler.SendNetworkEvent("rs_grab", 1);
    }
    ui bool RSWantsGrab() { return false; }

    override void NetworkProcess(ConsoleEvent e)       // play, every machine, same tic
    {
        if (e.Name != "rs_grab") return;
        if (e.Player < 0 || !playeringame[e.Player]) return;
        RSGrabState[e.Player] = clamp(e.Args[0], 0, 1);  // keyed on the SENDER, never consoleplayer
    }
}
```

(APIs: `UiTick` `events.zs:195`, `SendNetworkEvent` `events.zs:225`, `NetworkProcess` `events.zs:201`,
`ConsoleEvent` `events.zs:121-131`, `playeringame` `doombase.zs:23`, `MAXPLAYERS` `constants.zs:3`,
`clamp` `base.zs:821`.)

**Gotchas.**
- A ui function in a play class can read the handler's play fields but cannot write them (§4). Everything
  it wants changed must go through the event.
- Sending every rendered frame from `RenderOverlay` queues several commands per tic on a fast display.
  Send from `UiTick`, once per tic.
- `SendInterfaceEvent` is not a network call. It is how play code tells one player's ui something:
  it does nothing on machines where `playerNum != consoleplayer` (`events.cpp:1681-1682`).

### 6.2 CVars as a channel

- A `user` cvar is a per-player value every machine agrees on. Set it from a menu or ui code on the
  owner's machine; read it in play with `CVar.GetCVar('rs_lefty', players[n])`. It changes on all machines
  at the tic that executes the `DEM_UINFCHANGED` (`d_net.cpp:2266-2268`). The whole userinfo string is
  limited to 256 bytes per change (`d_netinfo.cpp:569-570`).
- A `server` cvar is one value for the game. Only settings controllers can change it in a netgame
  (`d_netinfo.cpp:658-663`); player 0 starts as one (`d_net.cpp:1724`). ACS `SetCVar` on a server cvar is
  run by the arbitrator only (`p_acs.cpp:4954-4960`).
- A `nosave` cvar is for ui only.

```
// CVARINFO
user   bool  rs_lefty      = false;   // per player, synced
server int   rs_ruleset    = 0;       // per game, synced
nosave float rs_hud_alpha  = 1.0;     // local; ui code only
```

```
// play scope
bool RSIsLefty(int pnum)
{
    let cv = CVar.GetCVar('rs_lefty', players[pnum]);
    return cv && cv.GetBool();
}
```

(APIs: CVARINFO keywords `d_main.cpp:1694-1716`; `CVar.GetCVar` `doombase.zs:82`; `GetBool`
`base.zs:698`.)

### 6.3 Buttons

`BT_USER1`..`BT_USER4` (`constants.zs:859-862`) are set from the `user1`..`user4` buttons
(`g_game.cpp:779-782`) and arrive in `players[i].cmd.buttons` on every machine. For a hold-to-do
mechanic this is the cheapest and lowest-latency synced input: no script on the sending side at all.

---

## 7. The VR data in a netgame

### 7.1 The fields and who writes them

How built: `grep -rn "AttackPos\b\|AttackAngle\b\|AttackPitch\b\|AttackRoll\b\|OffhandPos\b\|OffhandAngle\b\|OffhandPitch\b\|OffhandRoll\b\|HmdPosition\|OverrideAttackPosDir\|PlayInVR\|AttackDir\b\|OffhandDir\b" src`,
then every assignment kept. There are exactly three writer sites.

| Field | Declared | Writer 1: base `VRMode::SetUp` (every mode, also flat screen) | Writer 2: OpenXR `SetUp` | Writer 3: OpenVR `SetUp` |
|---|---|---|---|---|
| `PlayerInfo.PlayInVR` | `src/playsim/d_player.h:502`; `player.zs:3136` | `hw_vrmodes.cpp:437` (`= IsVR()`) | — | — |
| `Actor.OverrideAttackPosDir` | `src/playsim/actor.h:1652`; `actor.zs:276` | `hw_vrmodes.cpp:438` | — | — |
| `AttackDir`, `OffhandDir` (function pointers) | `actor.h:1659`, `:1666`; `actor.zs:858-859` | `hw_vrmodes.cpp:439-440` | — | — |
| `AttackPos` | `actor.h:1654`; `actor.zs:268` | `hw_vrmodes.cpp:442` (body fallback) | `hw_openxrdevice.cpp:593-596` | `gl_openvr.cpp:2527-2529` |
| `AttackAngle` | `actor.h:1656`; `actor.zs:271` | `hw_vrmodes.cpp:443` | `hw_openxrdevice.cpp:590` | `gl_openvr.cpp:2536` |
| `AttackPitch` | `actor.h:1655`; `actor.zs:269` | `hw_vrmodes.cpp:444` | `hw_openxrdevice.cpp:587-588` | `gl_openvr.cpp:2533` |
| `AttackRoll` | `actor.h:1657`; `actor.zs:270` | — | `hw_openxrdevice.cpp:591` | `gl_openvr.cpp:2537` |
| `OffhandPos` | `actor.h:1661`; `actor.zs:272` | `hw_vrmodes.cpp:442` | `hw_openxrdevice.cpp:606-609` | `gl_openvr.cpp:2543-2545` |
| `OffhandAngle` | `actor.h:1663`; `actor.zs:275` | `hw_vrmodes.cpp:443` | `hw_openxrdevice.cpp:603` | `gl_openvr.cpp:2552` |
| `OffhandPitch` | `actor.h:1662`; `actor.zs:273` | `hw_vrmodes.cpp:444` | `hw_openxrdevice.cpp:600-601` | `gl_openvr.cpp:2549` |
| `OffhandRoll` | `actor.h:1664`; `actor.zs:274` | — | `hw_openxrdevice.cpp:604` | `gl_openvr.cpp:2553` |
| `HmdPosition` | `actor.h:1668`; `actor.zs:277` | `hw_vrmodes.cpp:445` | — | — |

**Where the raw numbers come from on Quest.** The OpenXR writer above reads C globals that the wrapper
fills. The chain runs inside the render frame, start to end:

| Step | Where |
|---|---|
| `OpenXRDeviceMode::SetUp` calls `TBXR_FrameSetup()` first | `hw_openxrdevice.cpp:521-525` |
| `TBXR_FrameSetup` begins the XR frame, then calls `TBXR_GetHMDOrientation()` and `VR_HandleControllerInput()` | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1992-1999` |
| Head: `xrLocateSpace`, then `VR_SetHMDPosition` and `VR_SetHMDOrientation` | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1916-1929` |
| `hmdPosition[]` and the per-frame `positionDeltaThisFrame[]` are stored | `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:197-208` |
| `hmdorientation[]`, `playerYaw` are stored | `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:187-195` |
| Controllers are polled and passed to `HandleInput_Default` by control scheme | `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:397-416` |
| `weaponoffset[]` (controller minus head, rotated to the view yaw) and `weaponangles[]` | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:147-160` |
| Two-hand stabilising overrides `weaponangles[]`; the `weaponStabilised` flag | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:131-141`, `:163-175` |
| `offhandoffset[]`, `offhandangles[]` | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:183-195` |
| `positional_movementSideways/Forward` from the head's movement this frame | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215` |
| Stick movement `remote_movementSideways/Forward`; `snapTurn` | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:256-257`, `:273-301` |
| `VR_GetMove` hands these to the engine | `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:210-221` |

All of the hand and positional steps sit inside `if (getMenuState() == 0)`
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:121`). Buttons leave the wrapper as ordinary
engine button events (`Joy_GenerateButtonEvents`, `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:311-338`),
which is how they end up in the ticcmd.

**The wrapper has no network code.** Search:
`grep -n -i "netgame\|multiplayer\|consoleplayer\|Net_Write\|d_net\|usercmd\|ticcmd"` over
`QuestZDoom:Projects/Android/jni/QzDoom/*.cpp *.h` finds one line, an unused declaration
`bool isMultiplayer();` (`QuestZDoom:Projects/Android/jni/QzDoom/VrCommon.h:70`; no definition or caller
in either repo). The pose globals are plain process memory; nothing serialises them.

All three are called from the renderer: `RenderViewpoint` calls `vrmode->SetUp()` once per rendered view
(`src/rendering/hwrenderer/hw_entrypoint.cpp:142-143`), and the main view is rendered from `D_Display` as
`RenderView(&players[consoleplayer])` (`d_main.cpp:1069-1072`), only when `gametic != 0`
(`d_main.cpp:1063`).

### 7.2 Is any of it transmitted, or written for other players? No.

Settled from the source of both repos, on five counts:

0. **The Quest input layer only fills local globals** (§7.1, the chain table and the search under it).
1. **The writers address one player.** Each begins with
   `player_t* player = r_viewpoint.camera ? r_viewpoint.camera->player : nullptr`
   (`hw_vrmodes.cpp:434`, `hw_openxrdevice.cpp:551`, `gl_openvr.cpp:2406`) and writes `player->mo` only.
   `r_viewpoint.camera` is the console player's camera (`src/rendering/r_utility.cpp:962-968`, reached
   from `hw_entrypoint.cpp:421`). There is no loop over `players[]` in any writer, and no test of
   `netgame`, `multiplayer` or `consoleplayer` near them (search:
   `grep -n "netgame\|multiplayer\|consoleplayer" hw_vrmodes.cpp hw_openxrdevice.cpp gl_openvr.cpp
   src/QzDoom/*.cpp` finds two `players[consoleplayer]` lines used for drawing,
   `hw_openxrdevice.cpp:218` and `gl_openvr.cpp:789`).
2. **Nothing on the wire has room for it.** `usercmd_t` is buttons, three angles' deltas and three moves
   (`d_protocol.h:64-73`). No `DEM_` command carries a pose (§3.2). Search:
   `grep -n -i "attack\|offhand\|hmd" src/d_net.cpp src/d_net.h src/d_protocol.cpp src/d_protocol.h
   src/d_netinfo.cpp` has no hit. `d_net.cpp` includes `hw_vrmodes.h` (`d_net.cpp:75`) for one purpose:
   `TryRunTics` turns off the frame wait in VR (`d_net.cpp:1889-1893`).
3. **Nothing saves it.** `AActor::Serialize` (`p_mobj.cpp:215-418`) and `player_t::Serialize`
   (`p_user.cpp:1727-1837`) contain none of the names (search:
   `grep -n -i "attackpos\|offhand\|hmd\|playinvr\|overrideattack"` over both ranges finds only
   `"offhandweapon"` and `"premorphweaponoffhand"`, `p_user.cpp:1762`, `:1784`, which are weapon
   pointers).
4. **Nothing else assigns them.** The grep in §7.1 finds no assignment outside the three writers.

**What a remote player's hand fields contain on my machine.** Whatever the pawn was created with, and
that is zero: an actor's memory is a copy of its class defaults (`src/common/objects/dobjtype.cpp:430-431`),
and the root actor defaults are zero-filled past the object header (`src/gamedata/info.cpp:494-497`) and
copied down the class tree (`info.cpp:484-490`). The fields have no initialiser (`actor.h:1652-1668`).
So for `players[other].mo` on my machine, by code reading:

| Field | Value on my machine |
|---|---|
| `OverrideAttackPosDir` | false |
| `AttackPos`, `OffhandPos`, `HmdPosition` | (0, 0, 0) |
| all six angles | 0 |
| `players[other].PlayInVR` | false (`d_player.h:502`), **even if that player is in a headset** |
| `AttackDir`, `OffhandDir` | null function pointers. The ZScript thunks call them with no null test (`p_actionfunctions.cpp:5694-5712`), so calling `players[other].mo.AttackDir(...)` is a call through a null pointer. The same holds for any actor that was never the rendered camera's player, for the local pawn before the first rendered frame, and in a netgame for the local pawn in play scope for as long as it has only been rendered while predicted (the two pointers lie in the rolled-back memory, `actor.h:1659`, `:1666`; §7.4) |

**One exception makes it worse, not better.** If I spy on another player (`spynext`), my camera becomes
that player's pawn (`g_game.cpp:1057`), so `r_viewpoint.camera->player` is that player, and my renderer
writes **my** headset's pose and **my** `IsVR()` into **their** pawn and `player_t` on my machine
(`hw_vrmodes.cpp:434-445`). The values stay there after I stop spying, because nothing clears them.

### 7.3 Stock engine code that reads these fields inside the playsim

Every line below runs in play scope on every machine, and can take one branch on the owner's machine and
the other branch everywhere else. Whether the owner's machine really holds live values at a given tic depends
on player prediction (§7.4, first paragraph).

| Code path | Function | Lines | What differs |
|---|---|---|---|
| Autoaim | `P_AimLineAttack` | `p_map.cpp:4597-4612`, `:4647` | start point and direction come from the hand; the autoaim pitch is discarded |
| Hitscan | `P_LineAttack` | `p_map.cpp:4784-4803`, `:4888-4910` | origin `AttackPos`/`OffhandPos`, direction `AttackDir`/`OffhandDir` instead of body and view angles |
| `LineTrace` with `TRF_USEWEAPON` | `P_LineTrace` | `p_map.cpp:5185-5199`, `:5219` | same |
| Railgun | `P_RailAttack` | `p_map.cpp:5649-5665` | same |
| Use and puzzle-item use | `P_UseLines`, `P_UsePuzzleItem` | `p_map.cpp:6168-6190`, `:6289-6306` | extra use traces from each hand; also gated on the local cvar `use_mode` (`p_map.cpp:105`) |
| Sub-missiles | `P_SpawnSubMissile` | `p_mobj.cpp:7331-7344`, `:7374` | spawn point and direction |
| Player missiles | `P_SpawnPlayerMissile` | `p_mobj.cpp:7476-7498` | spawn point and direction |
| Recoil | `A_Recoil` | `p_actionfunctions.cpp:1294`, `:1302-1312` | skipped unless local `vr_recoil`; direction from the hand |
| Script turns | `A_SetAngle`, `A_SetPitch` | `p_actionfunctions.cpp:2907-2910`, `:2938-2941` | ignored for a player with `PlayInVR` |
| `A_SpawnItemEx` from a weapon | | `wadsrc/static/zscript/actors/attacks.zs:467-486` | spawn point and direction |
| `A_ThrowGrenade` | | `attacks.zs:591-603`, `:645` | same |
| `A_ChangeVelocity` with `CVF_RELATIVETOWEAPON` | | `wadsrc/static/zscript/actors/actions.zs:77-95` | gated on local `vr_recoil`, direction from the hand |
| `A_FireBullets` | | `wadsrc/static/zscript/actors/inventory/stateprovider.zs:101`, `:130-139` | spread base direction |
| `A_FireProjectile` | | `stateprovider.zs:262`, `:286-295` | aim |
| `A_CustomPunch`, `A_Punch`, `A_Saw`, Heretic staff/gauntlets/beak, Hexen fist and cleric staff, Strife dagger | | `stateprovider.zs:402`; `wadsrc/static/zscript/actors/doom/weaponfist.zs:58`, `:81`; `wadsrc/static/zscript/actors/doom/weaponchainsaw.zs:149`; `wadsrc/static/zscript/actors/heretic/weaponstaff.zs:63`; `wadsrc/static/zscript/actors/heretic/weapongauntlets.zs:132`; `wadsrc/static/zscript/actors/heretic/chicken.zs:93`; `wadsrc/static/zscript/actors/hexen/baseweapons.zs:60`; `wadsrc/static/zscript/actors/hexen/clericstaff.zs:90`; `wadsrc/static/zscript/actors/strife/weapondagger.zs:79` | the turn-to-target is skipped when `PlayInVR` is true or local `vanilla_melee_attack` is false |
| Heretic mace, phoenix rod; Strife grenade | | `wadsrc/static/zscript/actors/heretic/weaponmace.zs:66-78`, `:163-171`; `wadsrc/static/zscript/actors/heretic/weaponphoenix.zs:177-193`; `wadsrc/static/zscript/actors/strife/weapongrenade.zs:91-106` | spawn point and direction |
| 180-degree turn | `PlayerPawn.MovePlayer` | `player.zs:1349-1354` | instant in VR, stepped otherwise |
| Chainsaw pull | `PlayerPawn.PlayerThink` | `player.zs:1753` | forced forward move skipped in VR |
| Momentum damping | `PlayerPawn.MovePlayer` | `player.zs:1374-1388` | gated on local `vr_momentum`, `vr_momentum_threshold` (`hw_vrmodes.cpp:120-121`) |
| Weapon-relative offsets | | `p_map.cpp:4896`, `:5227`, `:5668`; `p_mobj.cpp:7503`; `attacks.zs:492` | gated on local `use_action_spawn_yzoffset` (`hw_vrmodes.cpp:123`) |

Separately, the renderer **moves the pawn** on the local machine only:

| Renderer write to play state | Lines | Sent? |
|---|---|---|
| Room-scale movement: `P_XYMovement(player->mo, ...)` with a velocity built from the headset's movement. **Live on Quest**: the wrapper feeds it the head's real displacement every frame outside menus (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:201-203`, `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215`) | `hw_openxrdevice.cpp:665-687`; `gl_openvr.cpp:2612-2634` | no |
| VR teleport: `P_LineTrace`, then `P_XYMovement` to the target | `hw_openxrdevice.cpp:612-648`; `gl_openvr.cpp:2557-2586` | no |
| Real crouch: `player->crouching = 10`, `player->crouchfactor = ...` | `hw_openxrdevice.cpp:574-578`; `gl_openvr.cpp:2516-2517` | no |
| Headset yaw and pitch | `hw_openxrdevice.cpp:715`, `:731` → `g_game.cpp:849`, `:875` | **yes**, through the ticcmd |

Haptics from `P_LineAttack` fire for any player's shot, not only the console player's
(`p_map.cpp:4758-4772`). That is presentation and does not affect sync, but in a netgame a remote
player's hitscan will rumble the local controllers, by code reading.

### 7.4 What follows for multiplayer on stock QZD 17.3

By source reading, not by test:

**First: what the owner's own playsim sees.** The renderer writes between tics, onto whatever state the
pawn is in at that moment. In a netgame that is usually the *predicted* pawn (§8). `P_PredictPlayer` has
saved the pawn's memory from `snext` to the end of the object (`p_user.cpp:1510-1513`). That is one raw copy, not
a list of fields: `snext` is the first member of `AActor` (`actor.h:1108-1109`), the position is the next
(`actor.h:1110`), and the hand fields are the last (`actor.h:1652-1669`). `P_UnPredictPlayer` copies the saved memory back before
the next real tics run (`d_net.cpp:2017`; `p_user.cpp:1670`) and restores `crouching` and `crouchfactor` with
the rest of the `player_t` (`p_user.cpp:1655`, `:356-358`). So what the renderer wrote after the backup (the
hand pose, `OverrideAttackPosDir`, the room-scale move, the real-crouch height) is gone before `G_Ticker`
reads it. `PlayInVR` is the exception: the `player_t` is copied field by field and `player_t::CopyFrom` does
not list it (`p_user.cpp:279-376`; search: `grep -n PlayInVR src/playsim/p_user.cpp` finds only the script
export at `:1946`), so it stays as the renderer set it.

Prediction is skipped, and the renderer's writes then stay, when no tic is unconfirmed (`gametic == maketic`,
`p_user.cpp:1498-1503`), when the player is not alive, during demo playback, and outside netgames
(`p_user.cpp:1486-1496`). No cvar switches it off (§8). So on
the owner's machine the real tics see the pose from the last frame rendered with no prediction outstanding.
That can be many frames old. For a pawn that has only ever been rendered while predicted it is still the
creation default: zero, and `OverrideAttackPosDir == false`. Which case a machine is in depends on packet
timing: a machine that already holds every other node's tic when it runs its own does not predict
(`lowtic` reaches `maketic`; `d_net.cpp:106-108`, `:947`, `:1919-1946`), and one that is waiting for a remote tic does.

**Single player is unaffected.** `netgame` is false there (`i_net.cpp:1020-1022`; also in a one-player
`-host 1` game, `i_net.cpp:711-714`), so `P_PredictPlayer` returns at its first test (`p_user.cpp:1491`),
`CF_PREDICTING` is never set, and `P_UnPredictPlayer` does nothing without it (`p_user.cpp:1636`). Each pass
of the main loop runs the tics and then renders (`d_main.cpp:1314`, `:1319`), so `G_Ticker`, `WorldTick` and
the weapon code read the pose the renderer wrote on the frame before, at most one frame old. Nothing below
in this section applies to a single-player game, except the bullet on demos.

- **Any play-scope logic that reads a hand or head field can desync**, because the value is real on at
  most one machine (and stale or zero even there while that machine predicts) and zero or false on the
  others. This is true of the engine's own code in §7.3, so it is true before a mod adds anything.
- **The `PlayInVR` branches differ on every tic, whatever prediction does.** On the VR player's own machine
  the renderer keeps `PlayInVR` true (`hw_vrmodes.cpp:437`) and the rollback leaves it alone (above); on
  every other machine that player's `PlayInVR` is false (`d_player.h:502`). So the first stock punch that
  connects turns the pawn to face the target on the other machines and not on the owner's
  (`stateprovider.zs:402-407`, `weaponfist.zs:81-86`; the owner's `vanilla_melee_attack` defaults to false,
  `g_game.cpp:133`). The pawn's yaw is in the checksum (§2.4). `A_SetAngle` and `A_SetPitch` on the pawn
  (`p_actionfunctions.cpp:2907-2910`, `:2938-2941`) and the 180-degree turn (`player.zs:1349-1359`) split the
  same way.
- **A netgame with a VR player and stock weapons diverges at the first shot that hits differently while
  the shooter's machine holds a live `OverrideAttackPosDir`**, that is, after any frame it rendered without
  prediction. On the shooter's machine the hitscan leaves the controller (`p_map.cpp:4784-4800`); on every
  other machine the same pawn has `OverrideAttackPosDir == false` and the shot leaves the body along the
  view angles (`p_map.cpp:4801-4804`). Different target, different damage. Damage consumes
  `pr_damagemobj` and changes health, both of which are in the checksum (§2.4), so the engine will
  usually report it about a second later. If the shooter's machine has predicted on every frame since
  the pawn was created, the flag is false there too and the shot leaves the body on every machine: in
  sync, but the hand does not aim the weapon.
- **Standing still is not safe either.** On Quest every small head movement becomes a local
  `P_XYMovement` of the pawn (§7.3, renderer table). On a frame rendered without prediction the move
  stays in the real state; the pawn's X, Y, Z are in the checksum (§2.4), so the VR player's position on
  their own machine drifts from the position every other machine computes, with no shot fired. On a
  frame rendered on a predicted pawn the move is rolled back: no drift, and the step in the room is lost.
- **`puristmode` does not make it safe.** It forces `OverrideAttackPosDir` false locally
  (`hw_vrmodes.cpp:438`), which aligns the aim paths, but `PlayInVR` is still true on one machine
  (`hw_vrmodes.cpp:437`; prediction does not roll it back, see above), so the melee, turn and `A_SetAngle`
  rows of §7.3 still differ, and the renderer-side movement rows still apply.
- **A netgame between flat-screen machines is not affected by these branches**: `IsVR()` is false in the
  base mode (`hw_vrmodes.h:77`), so `OverrideAttackPosDir` and `PlayInVR` are false on every machine
  unless someone sets the test cvar `vr_override_weap_pos` (`hw_vrmodes.cpp:147`, `:438`). The local
  cvars in §7.3 (`vr_recoil`, `vr_momentum`, `use_mode`, `vanilla_melee_attack`,
  `use_action_spawn_yzoffset`) still must match by hand.
- **Demos have the same problem.** A demo replays ticcmds (§10); the hand fields come from the playback
  machine's renderer. A demo recorded in VR with stock weapons will not replay faithfully, even in single
  player.

So: **fully synced VR multiplayer on a stock install is a WALL.** The missing piece is engine-side: the
pose is not in `usercmd_t` and the playsim reads renderer state. The two outcomes above are both failures:
either the local-only values reach the playsim and the machines diverge, or prediction wipes them and hand
aim and room-scale movement stop working for the VR player. A mod can only make sure that the mod's
own logic adds no further divergence (§7.5), and avoid the stock paths in §7.3 where it can.

### 7.5 What a mod can do: replicate its own pose

**BUILDABLE, cost S.** This recipe is for netgames and demos; a single-player mod can read the fields in
play scope directly (§7.4). Read the pose in ui scope on the owner's machine **at render time**, send it, and
let play code on every machine use only the sent copy. The read must not be in `UiTick`: `UiTick` runs
inside `G_Ticker` (`g_game.cpp:1429`), after `P_UnPredictPlayer` has put the pawn back (`d_net.cpp:2017`), so
in a netgame it sees rolled-back values, possibly zero (§7.4). `RenderOverlay` runs in the same frame as the
renderer's write, after it (`d_main.cpp:1071`, then `:1103-1116` → `shared_sbar.cpp:1234`). By code reading;
not compiled or run.

```
version "4.12"

class RSPoseHandler : EventHandler
{
    // Play data. Same on every machine. Indexed by the sender.
    Vector3 RSHandPos[MAXPLAYERS];
    double  RSHandYaw[MAXPLAYERS];
    double  RSHandPitch[MAXPLAYERS];
    bool    RSHandValid[MAXPLAYERS];

    // ui data. This machine only. Written each rendered frame, sent once per tic.
    ui Vector3 RSSeenRel;
    ui double  RSSeenYaw;
    ui double  RSSeenPitch;
    ui bool    RSSeen;

    override void RenderOverlay(RenderEvent e)          // ui: the only place the raw fields are read
    {
        let p = players[consoleplayer];
        // fields are stale while spying or on a camera
        RSSeen = p.mo != null && p.mo.OverrideAttackPosDir && p.camera == p.mo;
        if (!RSSeen) return;
        RSSeenRel   = p.mo.OffhandPos - p.mo.Pos;       // relative to the pawn as rendered
        RSSeenYaw   = p.mo.OffhandAngle;
        RSSeenPitch = p.mo.OffhandPitch;
    }

    override void UiTick()                              // ui, once per tic: send the last seen pose
    {
        if (!RSSeen) return;
        let b = new("NetworkBuffer");
        b.AddMapUnit(RSSeenRel.x); b.AddMapUnit(RSSeenRel.y); b.AddMapUnit(RSSeenRel.z);
        b.AddAngle(RSSeenYaw); b.AddAngle(RSSeenPitch);
        EventHandler.SendNetworkBuffer('rs_pose', b);
    }

    override void NetworkCommandProcess(NetworkCommand cmd)   // play: every machine
    {
        if (cmd.Command != 'rs_pose') return;
        int n = cmd.Player;
        if (n < 0 || !playeringame[n] || !players[n].mo) return;
        double x = cmd.ReadMapUnit(), y = cmd.ReadMapUnit(), z = cmd.ReadMapUnit();
        // Clamp: the sender is not trusted, and a bad value must be bad identically everywhere.
        Vector3 rel = (clamp(x, -128, 128), clamp(y, -128, 128), clamp(z, -128, 128));
        RSHandPos[n]   = players[n].mo.Pos + rel;
        RSHandYaw[n]   = cmd.ReadAngle();
        RSHandPitch[n] = cmd.ReadAngle();
        RSHandValid[n] = true;
    }
}
```

(APIs: `RenderOverlay`, `RenderEvent` `events.zs:181`, `:59`; `UiTick` `events.zs:195`; a `ui` field in a
mod class `zcc_compile.cpp:1502-1504`, `:1532-1533`; `OverrideAttackPosDir`, `OffhandPos`, `OffhandAngle`,
`OffhandPitch` `actor.zs:272-276`; `PlayerInfo.camera` `player.zs:3110`; `NetworkBuffer.AddMapUnit`, `AddAngle`
`events.zs:48-49`; `SendNetworkBuffer` `events.zs:227`; `NetworkCommandProcess` `events.zs:202`;
`NetworkCommand.Player`, `Command`, `ReadMapUnit`, `ReadAngle` `events.zs:13-14`, `:26-27`; `Actor.Pos`
`actor.zs:98`; `clamp` `base.zs:821`; `MAXPLAYERS` `constants.zs:3`; `playeringame` `doombase.zs:23`.)

**Gotchas.**
- Every gameplay use must read `RSHandPos[n]`, never `players[n].mo.OffhandPos`. One direct read in play
  scope undoes the whole scheme.
- The copy is at least one tic old, plus network delay. Design thresholds for that.
- `RenderOverlay` is not called while the HUD is toggled off (`hud_toggled`, `d_main.cpp:369`, `:1075`).
  The example then keeps sending the last pose it saw.
- 5 values of 4 bytes, plus the name and a 2-byte length (`events.cpp:500-502`), 35 times a second, per
  hand: on the order of 1 KB/s per hand per player.
- **Do not fire `LineAttack` from the pawn with the replicated direction.** When the caller is a player
  whose `OverrideAttackPosDir` is true, `P_LineAttack` replaces the direction with the live hand
  direction (`p_map.cpp:4784-4800`), and `LAF_ABSPOSITION` only replaces the origin
  (`p_map.cpp:4875-4878`). The same pawn on other machines uses the angles you passed. Fire from a
  helper actor that is not a player (`t1->player == NULL` skips the override, `p_map.cpp:4784`), or use
  `LineTrace` without `TRF_USEWEAPON` (`p_map.cpp:5185`) and apply damage yourself.
- `AimLineAttack` from the pawn has the same override (`p_map.cpp:4597`).
- The pawn's own position is also not perfectly shared when the headset moves in the room (§7.3), which is
  why the example sends the hand relative to the pawn and why this cannot be made exact from a mod.

---

## 8. Player prediction: your pawn's code runs extra times

In a netgame, after the confirmed tics are run, `TryRunTics` calls `P_PredictPlayer(&players[consoleplayer])`
(`d_net.cpp:2038`), and `P_UnPredictPlayer` before the next real tics (`d_net.cpp:2017`). On a pass where no
tic can be run yet but a tic of time has gone by, it undoes and redoes the prediction
(`d_net.cpp:1955-1961`, `:1996-2003`); on a pass with neither, the pawn is left as it was. The calls at
`d_net.cpp:1960-1961`, `:2002-2003`, `:2017` and `:2038` are the only ones (search:
`grep -rn "P_PredictPlayer\|P_UnPredictPlayer" src`). Prediction is skipped in single player, in demos and when the player is not alive
(`p_user.cpp:1485-1495`).

What it does: sets `CF_PREDICTING`, then for each unconfirmed tic copies the local command and calls
`P_PlayerThink(player)` and `player->mo->CallTick()` (`p_user.cpp:1525`, `:1590-1595`).

What it restores: the play RNG list (`p_user.cpp:1505`, `:1646`), the `player_t` fields that `CopyFrom`
lists (`p_user.cpp:1508`, `:1655`, `:279-376`; not `userinfo`, not `PlayInVR`; `camera`,
`settings_controller`, `inventorytics` and the pawn's `InvSel` are put back as they were just before the
restore, `p_user.cpp:1648-1660`, `:1722-1723`), the pawn's raw memory from `snext` to the end of the object
(`p_user.cpp:1510-1513`, `:1670`), the pawn's `ViewPos` (`p_user.cpp:1517-1521`, `:1673-1677`) and its
links into sectors and the blockmap (`p_user.cpp:1527-1560`, `:1679-1720`).

That restore is blind: it also throws away anything written to the pawn or the `player_t` between
`P_PredictPlayer` and `P_UnPredictPlayer` by code outside the tic, which is what the VR renderer does
(§7.4).

What it does not restore: anything else. If a `PlayerPawn.Tick` or `PlayerThink` override, or a function
they call, spawns an actor, changes an inventory item's fields, changes another actor, writes a handler
field or plays a sound during prediction, that effect happens once more per predicted tic on the local
machine only. Stock code guards such effects with `player.cheats & CF_PREDICTING`
(`constants.zs:1193`; examples `player.zs:1441`, `:1554`, `:1780`, `:1790`). After the guard at
`player.zs:1790`, weapon psprites, use, damage counters and environment checks are all skipped while
predicting (`player.zs:1790-1813`).

```
class RSPawn : DoomPlayer
{
    override void Tick()
    {
        Super.Tick();
        if (player && (player.cheats & CF_PREDICTING)) return;   // no world side effects while predicting
        // ... spawn, give, damage, write handler state ...
    }
}
```

(APIs: `DoomPlayer` `wadsrc/static/zscript/actors/doom/doomplayer.zs:6`; `PlayerPawn.Tick`
`player.zs:148`; `CF_PREDICTING` `constants.zs:1193`.)

`cl_noprediction` exists as a cvar (`p_user.cpp:109`) but is not tested in `P_PredictPlayer`
(`p_user.cpp:1485-1495`); search `grep -rn "cl_noprediction" src` finds the declaration and one `EXTERN`
only.

---

## 9. Joins, leaves, bots, spectators

**Join.** Only at the handshake (§2.1). There is no code path that adds a human player to a running game
(search: `grep -n -i "join" src/d_net.cpp` is empty; `i_net.cpp` has only the start-up `-join`). A late
`-join` is refused outright: a running game answers a pre-game packet from an unknown address with
`PRE_IN_PROGRESS` (`i_net.cpp:345-352`), and the joiner stops with "The game was already started."
(`i_net.cpp:811-813`). The only writers of `playeringame[n] = true` are the handshake (`d_net.cpp:1480`,
`:1768`) and the bot spawner (`src/playsim/bots/b_game.cpp:390`).
`PlayerEntered` therefore fires at level start for every player in the game
(`src/g_level.cpp:1507`), not on a later connect. It is suppressed while restoring a savegame unless
returning to a hub (`events.cpp:853-858`). `PlayerEvent.IsReturn` (`events.zs:118`) is the hub flag.

**Spawn and death.** `PlayerSpawned` on first spawn in a level, `PlayerRespawned` on a reborn
(`p_mobj.cpp:5836-5862`, `p_user.cpp:753-754`), `PlayerRespawning` as a veto before a reborn
(`g_game.cpp:1901`), `PlayerDied` (`p_interaction.cpp:632`). All play scope, all machines.

**Leave.** A node that quits sends `NCMD_EXIT` four times (`d_net.cpp:1796-1828`). On receipt
`PlayerIsGone` sets that player's `playerstate = PST_GONE` (`d_net.cpp:806-814`, `:712-715`) and, if the
arbitrator left, picks a new one (`d_net.cpp:733-746`). At the top of the next `G_Ticker` the player is
removed by `G_DoPlayerPop` (`g_game.cpp:1253-1256`): `playeringame[n] = false` (`g_game.cpp:1962`),
other players' cameras on that pawn are reverted (`g_game.cpp:1969-1980`), `PlayerDisconnected` fires
(`g_game.cpp:1986`), ACS `DISCONNECT` scripts start (`g_game.cpp:1988`), and the pawn is destroyed
(`g_game.cpp:1989-1999`). `PlayerDisconnected` handlers run in reverse registration order
(`events.cpp:908-914`). In peer-to-peer mode the removal happens on the tic at which each machine
processes the exit packet; the source does not tie it to a tic number (see "Not settled").

**After `PlayerDisconnected`, `players[n].mo` is null** (`g_game.cpp:1999`). Any per-player array in a
mod must tolerate that.

**Bots.** A bot is a player with `PlayerInfo.bot` set (`player.zs:3118`). It is added on all machines by
`DEM_ADDBOT` (`d_net.cpp:2331-2333`; the bot master only acts on the arbitrator,
`src/playsim/bots/b_game.cpp:137-138`). Its ticcmd is computed by a thinker on every machine and written
into `netcmds[]` (`src/playsim/bots/b_think.cpp:61`, `src/playsim/bots/b_bot.cpp:139-153`), so it is
synced by determinism, not by transmission. Bots are skipped by the consistency check
(`g_game.cpp:1407`). A bot never has a hand pose and never sends net events.

**Spectators.** None. Search: `grep -rn -i "spectat" src/playsim/d_player.h src/g_game.cpp src/d_net.cpp
wadsrc/static/zscript/actors/player/player.zs` has no hit. Over all of `src` and `wadsrc/static/zscript` the
word appears in a comment listing another port's ACS functions (`p_acs.cpp:4786`), in a third-party file, and
in `class SpectatorCamera : Actor` (`wadsrc/static/zscript/actors/shared/camera.zs:132`), which is a camera
actor to look through, not a player state. The closest thing is `spynext`, which is local
(§3.6, §7.2).

---

## 10. Demos and savegames

**Demos follow the netplay rules exactly, because they are the same stream.** While recording,
`G_WriteDemoTiccmd` copies each player's special stream and usercmd into the demo
(`g_game.cpp:2715-2742`). On playback `G_ReadDemoTiccmd` feeds them back through the same
`Net_DoCommand` (`g_game.cpp:2659-2703`). The header stores the RNG seed and **the recorder's
`consoleplayer`** (`g_game.cpp:2801-2802`; read at `g_game.cpp:2958-2965`), the userinfo of every player
(`g_game.cpp:2806-2816`, `:2972-2980`) and the cvars flagged `CVAR_SERVERINFO` or `CVAR_DEMOSAVE`
(`g_game.cpp:2828-2831`, `:2968-2970`).

Not in a demo: any local cvar, the screen size, the wall clock, the VR pose, and anything a console
command did without a `DEM_` write. `switchhand` is one: it calls the pawn's `SwitchWeaponHand` virtual
directly (`g_game.cpp:335-350`). So is `invnext`/`invprev` (`g_game.cpp:496-518`) and the spy commands
(`g_game.cpp:1066-1082`). Bots do nothing on playback at the master level (`b_game.cpp:137`). The
consistency check is off during playback (`g_game.cpp:1407`), so a diverged demo gives no message.

**Savegames in a netgame.**
- Saving is a net command: `DEM_SAVEGAME` makes every machine save, each rewriting the path to its own
  save folder (`g_game.cpp:890-898`, `d_net.cpp:2509-2523`). Autosaves are off in multiplayer
  (`d_net.cpp:2525-2538`).
- Loading from the menu or by quickload is refused in a netgame (`wadsrc/static/menudef.txt:284-288`,
  `src/menu/doommenu.cpp:313-317`, `:547-554`). The remaining route is `-loadgame` on the command line
  (`d_main.cpp:3642-3651`); the source has no check that all machines load the same file.
- What a save holds that matters here: server cvars (`g_game.cpp:2572`), `Level.time`
  (`g_game.cpp:2574-2579`), every named play RNG (`g_game.cpp:2586`), each `player_t` including
  `camera` and `inconsistant` (`p_user.cpp:1733`, `:1766`).
- What it does not hold: the VR fields (§7.2), client RNGs (§5), `gametic` (§3.6), and static event
  handlers, which are flagged transient when registered (`events.cpp:335-338`).

---

## 11. Game rules a mod can read

All of these are safe in play scope: they are server cvars (§3.7), synced globals, or map data.

| Read | Where | Meaning |
|---|---|---|
| `multiplayer` | `base.zs:198`; `g_game.cpp:3317` | more than a plain single-player game (also true in a one-player `-host 1` game `i_net.cpp:711-714`, and in a net demo, `g_game.cpp:2982-2984`) |
| `deathmatch` (int) | `g_game.cpp:125` | 0 = co-op or single. Stock use: `player.zs:274` |
| `teamplay` | `g_game.cpp:256` | |
| `alwaysapplydmflags` | `g_cvars.cpp:52` | stock use: `wadsrc/static/zscript/actors/inventory/weapons.zs:880` |
| `dmflags`, `dmflags2`, `dmflags3` (int) | `d_main.cpp:434`, `:510`, `:583` | the raw bit sets. ZScript has no `DF_` constants (search: `grep -n "\bDF_\|DF2_\|DF3_" constants.zs` finds none), so read the named flag cvars below |
| Flag cvars on `dmflags`: `sv_nohealth`, `sv_noitems`, `sv_weaponstay`, `sv_falldamage`, `sv_oldfalldamage`, `sv_samelevel`, `sv_spawnfarthest`, `sv_forcerespawn`, `sv_noarmor`, `sv_noexit`, `sv_infiniteammo`, `sv_nomonsters`, `sv_monsterrespawn`, `sv_itemrespawn`, `sv_fastmonsters`, `sv_nojump`, `sv_allowjump`, `sv_nofreelook`, `sv_allowfreelook`, `sv_nofov`, `sv_noweaponspawn`, `sv_nocrouch`, `sv_allowcrouch`, `sv_cooploseinventory`, `sv_cooplosekeys`, `sv_cooploseweapons`, `sv_cooplosearmor`, `sv_cooplosepowerups`, `sv_cooploseammo`, `sv_coophalveammo`, `sv_instantreaction` | `d_main.cpp:463-493` | one bit each, read as bool (`codegen.cpp:7419-7421`) |
| Mask cvars: `sv_crouch`, `sv_jump`, `sv_fallingdamage`, `sv_freelook` | `d_main.cpp:496-499` | read as int (`codegen.cpp:7424-7426`) |
| Flag cvars on `dmflags2`: `sv_weapondrop`, `sv_noteamswitch`, `sv_doubleammo`, `sv_degeneration`, `sv_nobfgaim`, `sv_barrelrespawn`, `sv_keepfrags`, `sv_norespawn`, `sv_losefrag`, `sv_respawnprotect`, `sv_samespawnspot`, `sv_infiniteinventory`, `sv_killallmonsters`, `sv_noautomap`, `sv_noautomapallies`, `sv_disallowspying`, `sv_chasecam`, `sv_disallowsuicide`, `sv_noautoaim`, `sv_dontcheckammo`, `sv_killbossmonst`, `sv_nocountendmonst`, `sv_respawnsuper`, `sv_nothingspawn`, `sv_alwaysspawnmulti`, `sv_novertspread`, `sv_noextraammo` | `d_main.cpp:549-575` | |
| Flag cvars on `dmflags3`: `sv_noplayerclip`, `sv_coopsharekeys`, `sv_localitems`, `sv_nolocaldrops`, `sv_nocoopitems`, `sv_nocoopthings`, `sv_rememberlastweapon`, `sv_pistolstart` | `d_main.cpp:587-594` | |
| `compat_*` flag cvars (49 of them) | `d_main.cpp:695-743` | compatibility bits; also `Level.compatflags`, `compatflags2` (`doombase.zs:482-483`) |
| The other server cvars | §3.7 | e.g. `sv_ammofactor` (stock use `weapons.zs:799`), `sv_disableautohealth` (`wadsrc/static/zscript/actors/player/player_inventory.zs:303`), `teamdamage`, `fraglimit`, `timelimit`, `skill` |
| `G_SkillName()` | `doombase.zs:121` | |
| `G_SkillPropertyInt(p)`, `G_SkillPropertyFloat(p)` | `doombase.zs:122-123`; `src/gamedata/g_skill.cpp:428`, `:483` | `p` is one of `SKILLP_FastMonsters` .. `SKILLP_SpawnMultiCoopOnly` (int) or `SKILLP_AmmoFactor` .. `SKILLP_KickbackFactor` (float), `constants.zs:1031-1058` |
| `Level.teamdamage`, `Level.nomonsters`, `Level.allowrespawn` | `doombase.zs:458`, `:468-469` | |
| `Level.IsJumpingAllowed()`, `IsCrouchingAllowed()`, `IsFreelookAllowed()` | `doombase.zs:499-501` | combine map flags and dmflags |
| `players[i].GetTeam()`, `GetUserName()`, `GetAutoaim()`, `GetNeverSwitch()`, `GetGender()`, `GetPlayerClassNum()`, `GetSkin()`, `GetColor()`, `GetClassicFlight()`, `GetNoAutostartMap()` | `player.zs:3149-3168` | userinfo; synced |
| `Actor.isTeammate(other)`, `isFriend`, `isHostile` | `actor.zs:724`, `:861-862` | |
| `playeringame[i]`, `players[i].bot`, `players[i].settings_controller`, `Net_Arbitrator` | `doombase.zs:23`; `player.zs:3118`, `:3115`; `doombase.zs:15` | |
| ACS `GameType()`, `GameSkill()`, `PlayerCount()`, `PlayerInGame`, `PlayerIsBot` | `p_acs.cpp:8886-8903`, `:9818-9829` | |

ACS scripts started with `puke` in a netgame must be declared `net` unless `sv_cheats` is on
(`p_acs.cpp:10554-10568`).

---

## 12. Ten rules for sync-safe mod code

These rules are for a mod that must stay in sync in a netgame or replay in a demo. In a single-player game
there is one machine and no prediction (`i_net.cpp:1020-1022`, `p_user.cpp:1491`), so breaking rules 2 to 6,
9 or 10 cannot desync anything there; it only means the mod will not survive a netgame or a demo later.

1. **Declare `version "2.4"` or higher in every ZScript file** (4.12 if you use `SendNetworkCommand`).
   With no version the file is parsed as 2.3: all of its code is forced to play and it cannot use event
   handlers (`zcc_parser.cpp:477`; `zcc_compile.cpp:979-983`, `:2500-2503`, `:900-903`; §4, item 1).
2. **Play code decides from play state only.** The world is rebuilt on each machine from inputs alone
   (`d_net.cpp:1277-1285`); nothing corrects a machine that computed something else
   (`g_game.cpp:1410-1413`).
3. **Never branch play code on `consoleplayer`, except to choose a message, a sound or a local visual.**
   It is a different number on each machine (`d_net.cpp:1726`). Key gameplay on `e.Player`,
   `cmd.Player` (`d_protocol.cpp:493-512`) or the actor's `player`.
4. **Never read a hand, head, `PlayInVR` or `OverrideAttackPosDir` value in play scope.** They are written
   by the renderer for the local camera's player only (`hw_vrmodes.cpp:434-445`,
   `hw_openxrdevice.cpp:551`, `:587-609`) and are zero on every other machine (`info.cpp:494-497`). In a netgame
   they are also stale or zero on the owner's own machine while it predicts (`p_user.cpp:1670`; §7.4). Read
   them in ui at render time and send them (§7.5). In single player a play-scope read sees the last rendered
   frame's pose and works (§7.4).
5. **Send every local decision through `SendNetworkEvent`, `SendNetworkCommand` or `SendNetworkBuffer`**
   (`events.zs:225-227`), and act in `NetworkProcess` / `NetworkCommandProcess` (`events.zs:201-202`),
   which run on every machine with the sender's number (`d_net.cpp:2759-2791`). Keep payloads small: the
   packet buffer is 14000 bytes and the copy is unchecked (`i_net.h:23`; `d_net.cpp:1279-1283`).
6. **In play scope read only `server` cvars by name and `user` cvars through
   `CVar.GetCVar(name, players[n])`.** Those are the only two classes ever transmitted
   (`d_net.cpp:1568`, `d_netinfo.cpp:654-680`, `:545-575`). `nosave` and engine-local cvars are per
   machine (`d_main.cpp:1735-1739`; `c_cvars.h:75`).
7. **Play code uses `random[...]`/`frandom[...]`; ui code uses `crandom[...]`/`cfrandom[...]`.** The two
   live in separate lists (`m_random.cpp:426-452`). Both lists are seeded from the host's seed
   (`d_net.cpp:1567`; `m_random.cpp:305-317`), but only the play list is saved and rolled back
   (`m_random.cpp:343-369`, `:456-470`), and ui code runs a different number of times on each machine.
8. **Keep time in tics.** Use `Level.time`, `Level.maptime` or `Level.totaltime` (`doombase.zs:425-427`;
   advanced at `p_tick.cpp:182-184`; saved at `g_game.cpp:2578`). Never `MSTime()`, `MSTimeF()` or
   `System.GetTimeFrac()` in play (`dobject.cpp:659-667`; `vmnatives.cpp:1280-1283`), and not `gametic`
   if the game may be loaded (`d_net.cpp:369`).
9. **Guard world side effects in pawn code with `CF_PREDICTING`.** In a netgame the console player's
   `PlayerThink` and `Tick` are re-run and only the pawn, the `player_t` and the RNGs are rolled back
   (`p_user.cpp:1590-1595`, `:1646-1670`; `constants.zs:1193`).
10. **Do not ask the machine anything from play scope.** No `Screen.*` size (`base.zs:554-573`), no
    `StringTable.Localize` result used for logic (`base.zs:851`), no `IsActorPlayingSound`
    (`actor.zs:1209`), no `CheckLocalView` (`actor.zs:730`), no `players[n].camera`
    (`g_game.cpp:1057`), no `InvSel` (`player.zs:28`), no `demoplayback` (`base.zs:227`). The full list
    is §3.6.

And one rule about what you cannot fix: **stock weapons and stock VR movement already break rule 4**
(§7.3). A mod that follows all ten is sync-safe in itself; a netgame it runs in is not, as soon as one
player wears a headset (§7.4). Single player is not affected.

---

## 13. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| `SendNetworkEvent` | 1 + name + 1 + 12 + 1 bytes appended to a growable buffer (`events.cpp:386-392`; `d_net.cpp:232-253`) | S |
| `NetworkBuffer` per tic | one small object allocation plus a byte loop (`events.cpp:495-539`) | S |
| `NetworkProcess` / `NetworkCommandProcess` | one VM call per handler per command; the payload is copied into an array first (`d_net.cpp:2775-2791`) | S |
| Pose replication, both hands, 35 Hz | about 2 KB/s per player of traffic; negligible CPU | S |
| Prediction | netgames only: one extra `P_PlayerThink` + pawn `Tick` per unconfirmed tic, redone after each batch of real tics (`d_net.cpp:2038`) and, with the frame wait off as in VR (`d_net.cpp:1889-1893`), on each pass where a tic of time has gone by but none can run (`d_net.cpp:1949-1962`) | S-M with a heavy pawn `Tick` |
| Lockstep itself | every machine waits for the slowest (`d_net.cpp:1975-2006`). A Quest that drops below 35 tics/s slows every player | L when it happens; not a mod cost |

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Other players' hand and head pose | not in `usercmd_t` (`d_protocol.h:64-73`), no `DEM_` command (§3.2), writers address the local camera's player only (`hw_vrmodes.cpp:434`) | replicate from mod code (§7.5); values are one tic or more late |
| Synced VR aiming with stock weapons | `P_LineAttack` and friends read renderer-written fields in the playsim (`p_map.cpp:4784-4800`, §7.3) | mod-owned weapons that fire from a non-player helper using replicated data |
| Synced room-scale movement, VR teleport, real crouch | the renderer moves the pawn and writes `crouchfactor` locally (`hw_openxrdevice.cpp:574-578`, `:612-648`, `:665-687`), from wrapper globals that are never sent (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215`) | none from a mod |
| Hand aim and room-scale movement that keep working on the owner's machine while it predicts | `P_UnPredictPlayer` copies the saved pawn over the renderer's writes before each real tic (`p_user.cpp:1670`, `d_net.cpp:2017`) | none for stock weapons; a mod's own aim uses the replicated copy (§7.5) |
| `PlayInVR` for another player | written only for the local camera's player (`hw_vrmodes.cpp:437`) | each player announces it with a `user` cvar or a net event |
| A VR setting every machine agrees on | no `vr_*` cvar is `CVAR_SERVERINFO` or `CVAR_USERINFO` (`hw_vrmodes.cpp:56-161`) | mirror the needed ones into your own `user` cvars from ui code |
| Mid-game join | players fixed at the handshake (`d_net.cpp:1767-1768`) | restart the session |
| Spectators | no such player state (search in §9) | `spynext` (local view only) |
| Resync after a desync | mismatch only sets a field (`g_game.cpp:1410-1413`) | detect and tell the players; restart |
| A strong desync check | 16 bits of four RNG seeds and one pawn (`g_game.cpp:1416-1418`) | add your own: send a hash of mod state by net event and compare in `NetworkProcess` |
| Verifying that all machines run the same mod files | handshake compares `NETGAMEVERSION` only (`d_net.cpp:1473-1478`) | send a mod version number by net event at level start and compare |
| A safe `AttackDir()` / `OffhandDir()` on another player's pawn | null function pointer, no null test (`p_actionfunctions.cpp:5694-5712`; set only at `hw_vrmodes.cpp:439-440`) | never call them on an actor that is not the console player's pawn, and in a netgame not in play scope at all (§7.2) |
| Loading a save inside a running netgame | refused (`menudef.txt:284-288`, `doommenu.cpp:547-554`) | `-loadgame` on every machine at start |

---

## Not settled

| Question | Why the source does not settle it | What would settle it |
|---|---|---|
| Does a two-machine VR game with stock weapons show "Out of sync" in practice, and how soon? | The code paths differ per machine (§7.3), but whether the shooter's machine holds live hand values at a given tic depends on prediction timing (§7.4), and whether the 16-bit check trips depends on play. The `PlayInVR` branches differ regardless of timing (§7.4) | Two headsets (or one headset and one flat-screen build), co-op on MAP01, fire the pistol at a monster from an off-axis hand; watch for the green HUD line and compare monster health |
| How fast does a Quest player's pawn drift from the other machines' copy through room-scale movement alone? | That the move is local is settled (§7.3: the wrapper assigns the head displacement at `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215` and the engine applies it locally at `hw_openxrdevice.cpp:665-687`). It stays only on frames rendered without prediction (§7.4). The size depends on timing and on how the player moves | Log the pawn's position on two machines while the Quest player steps sideways without touching the stick |
| On each machine of a real netgame, how often is a frame rendered with no prediction outstanding? | It depends on when remote tics arrive relative to the local tic (`d_net.cpp:1919-1946`; `p_user.cpp:1498-1503`), and a machine that is not the arbitrator also shifts its own tic clock to stay just ahead of the arbitrator's (`d_net.cpp:1316-1391`); the source gives the rule, not the mix | Two machines, one in VR; print `OverrideAttackPosDir` and `AttackPos` of the VR player's pawn from `WorldTick` on the VR machine, on a LAN and over a slow link |
| Does the §7.5 example compile and deliver a fresh pose? | Built from the declarations and the call order (`d_main.cpp:1071-1116`); not compiled | Compile it; log the received pose on a second machine |
| Is a player's removal on leave applied on the same tic on every machine in peer-to-peer mode? | `PlayerIsGone` is called when the exit packet is read (`d_net.cpp:806-814`); no tic number is attached | Three machines, one quits; log `Level.maptime` inside `PlayerDisconnected` on the other two |
| Does the plain-data-object loophole (§4, item 3) compile exactly as described? | Derived from `scopebarrier.cpp:174-202`; not compiled here | A ten-line ZScript test: play creates the object, ui writes a field through a local, play reads it |
| Does a null `AttackDir` call crash or get caught? | The thunk has no test (`p_actionfunctions.cpp:5694-5702`); behaviour of a null call is platform-dependent | Call `AttackDir` on a monster in single player on the device |
| Does a mod RNG named like an engine RNG (for example `random[Chase]`) share the engine's generator and so enter the checksum? | The lookup hashes the spelling returned by the name table (`codegen.cpp:8319`; `m_random.cpp:426-452`), and which spelling was registered first was not traced | Print `random[Chase]` sequences with and without monster activity |
| What happens to mod state held in a per-map `EventHandler` across a netgame save and `-loadgame`? | Static handlers are transient (`events.cpp:335-338`); serialization of non-static handlers was not traced for this report | Save and reload with a counter in a handler field |
| Do two different mod versions really pass the handshake? | No file check exists in the net start-up code (§2.1, both searches). Not run | Start a two-machine game with one changed ZScript constant |
| How large can one tic's special stream be before packets break in practice? | The copy is unchecked against a 14000-byte buffer (`d_net.cpp:1279-1283`); the transport's own datagram limit is outside these files | Send growing `NetworkBuffer` sizes between two machines |

---

## Conflicts with other reports

1. **`VR_MELEE_ON_QUESTZDOOM_2026-10-24.md`, Part One §7.3** says: "The consistency sum includes
   `StaticSumSeeds()` (`g_game.cpp:1367`), so any playsim RNG consumed on only one machine desyncs."
   The first half is right. But `StaticSumSeeds` sums four named engine RNGs only
   (`g_game.cpp:1225-1237`). A mod RNG, or any engine RNG other than `pr_spawnmobj`, `pr_acs`,
   `pr_chase`, `pr_damagemobj`, is not in the sum. Consuming it on one machine still diverges the
   simulation, but the engine does not detect it until the divergence reaches one of those four seeds or
   a player's position, angles or health. The advice stands; the detection claim is too strong.

2. **Same document, Part One §7.1**, row "`LineAttack`/`LineTrace` from numbers everyone has: yes, pure
   playsim once origin and direction are replicated values", and the §7.2 recipe's "or `LineAttack` with
   `LAF_ABSPOSITION`". This needs a caveat. If the calling actor is a player pawn whose
   `OverrideAttackPosDir` is true, `P_LineAttack` overwrites the direction with the live hand direction
   on that machine (`p_map.cpp:4784-4800`) whatever angles were passed, and `LAF_ABSPOSITION` replaces
   only the origin (`p_map.cpp:4875-4878`). The claim holds for a caller that is not a player, and for
   `LineTrace` without `TRF_USEWEAPON` (`p_map.cpp:5185`).

3. **`_BASELINE_FACTS.md` §1a** says of `OverrideAttackPosDir`: "Gate your hand-reading code on it:
   when it is false you are not in VR and the Attack/Offhand values are degenerate." True for the console
   player. For any other player's pawn the flag is always false on my machine, VR or not
   (`hw_vrmodes.cpp:434-438`; §7.2), so the gate cannot be used in play scope to learn whether *that*
   player is in VR. The same applies to `PlayInVR` (`hw_vrmodes.cpp:437`). Not a contradiction of the
   baseline, but a limit it does not state.

4. **`_BASELINE_FACTS.md` §3** cites `hw_openxrdevice.cpp:600-603` and `gl_openvr.cpp:2549-2552` as where
   "the hand and head poses are written". Those ranges are the offhand angle lines. The full write sites
   are `hw_openxrdevice.cpp:587-609` and `gl_openvr.cpp:2527-2553`, and `HmdPosition` is written only at
   `hw_vrmodes.cpp:445`. The conclusion in that section is unaffected.
