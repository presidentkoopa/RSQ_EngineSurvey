# 05. Netplay: how a game with friends works, from the lobby to the last map

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 and iAmErmac's DoomXR (28e693e).
**Question answered:** what happens, step by step, when friends play together in REMA? Which parts came with UZDoom, which
from DoomXR, which are REMA's own, and what do the tests really prove?

**Checked:** the source was read end to end for this area, and every line cited here was opened. **Not checked:** nothing was
compiled or run. Test results quoted here are the project's own, from the file named beside them.

What can go wrong and put two PCs out of step is in `06`. Read that one first if you read only one. Holsters and grabbing are
in `04`, the avatar in `02`, `03` and `07`.

---

## In plain words

1. One player hosts. Friends pick his room from a list, type his address, or start with a shortcut. Nobody restarts the
   game any more.
2. Each PC runs the whole game. Thirty-five times a second it sends a tiny note: which buttons, which way you look, where
   your hands and head are. The host passes the notes round.
3. If you have the wrong mods, you can fetch them from the host with one button.
4. A friend can come in late. Everyone stops for a moment and starts again from the host's picture of the game.
5. If two PCs ever disagree, the same trick puts them back together. By reading, with monsters on, the trouble can come
   straight back. `06` starts with that.
6. If the host leaves properly, someone else becomes the host. If his game crashes, the game ends for all.
7. Between maps everyone presses ready, and you can vote for the next map.
8. A headset player and a flat-screen player can play together. Your friend sees your real hands.
9. You can talk. **Your microphone is on by default** as soon as you are in a room.
10. Almost all of the VR and lobby part is REMA's own work. The basic "send notes round" part is UZDoom's.
11. Two things need care: **anyone who can reach the host can download his mods, password or not**, and **a bad host can put any
    file anywhere on your PC that your own account can write**. That is enough to take the PC over. Join only people you trust.
12. The tests are good for walking, shooting and joining. They never start a game from the menu, which is how you do it.

---

## 1. The table

| Feature | What it does | Who uses it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| Tic command (2) | Buttons, view, hands, head | everything | yes | COMMAND | about 60 bytes a tic for a VR player, before packing | - | CORE |
| Body trackers in the command (2.3) | Room for chest, legs, feet | nothing | never sent | COMMAND | one compare a tic | - | CUT? |
| Lockstep and relay (3) | Runs the same tics everywhere | netplay | yes | SYNCED | - | - | CORE (stock) |
| Join handshake, version and file check (4) | Lets the right people in | netplay | yes | - | - | - | CORE |
| Lobby from the title (5) | Host and join without a restart | netplay | yes | - | - | boot lobby, old restart path | CORE |
| Room list and server list (6) | Finds rooms | netplay | yes | LOCAL | one small web fetch | - | KEEP |
| Mod download (7) | Fetches the host's files | netplay | yes, no off switch | LOCAL | - | - | KEEP, fix |
| Voice (8) | Talking | netplay | yes, open mic | LOCAL | 48 kbit/s per listener while talking | - | KEEP |
| Late join (9) | Come in mid-game | netplay | yes | SYNCED | everyone reloads | - | CORE |
| Self-repair (10) | Loads the host's snapshot on everyone | netplay | yes | SYNCED | everyone reloads | - | CORE |
| Out-of-step check (10.1) | Compares the world every tic | netplay | yes | SYNCED | one pass over all things, every tic | old check behind it, dead | CORE |
| Save and load in a netgame (11) | `netplay_load` | netplay | command | SYNCED | - | - | KEEP |
| Host leaving (12) | Next player takes over | netplay | yes | SYNCED | one repair | - | CORE |
| Ready vote and map vote (13) | End of map | netplay | yes | COMMAND | - | - | KEEP |
| Early run ("prediction") (14) | Hides delay on your own PC | netplay | yes | LOCAL | your turn runs again each frame | - | CORE (stock) |
| Gun seats (15) | Your shots leave your own gun's barrel | RS_Avatar | yes | COMMAND | a few rows once | - | CORE |
| Script turn setting (15) | Mods may not spin your view | VR players | yes | SYNCED | - | - | KEEP |
| Packet limits (16) | Heavy mods no longer burst a packet | ordinary mods | yes | - | - | - | CORE |
| Ghost players (17) | A recording plays as a friend | testing | no | COMMAND | - | replay files | KEEP |
| Replay files (17) | Hands from a file | test suite | no | COMMAND | - | ghosts | KEEP |
| Sync log and diff (17) | Finds what went wrong | test suite | no | LOCAL | - | telemetry log | KEEP |
| Spectators (18) | - | - | does not exist | - | - | - | - |

---

## 2. The tic command: the note each player sends

### 2.1 What is in it

The structure is `usercmd_t` (`src/d_protocol.h:168-186`).

| Part | Size | From | Contents |
|---|---|---|---|
| Buttons | 1-4 bytes, when changed | stock | |
| Turn, look, roll, walk, strafe, up | 2 bytes each, when changed | stock | |
| Gun aim up/down and left/right | 2 + 2 | **REMA** | where the gun points (`:174-175`) |
| Main hand | 12 | **REMA** | place and angles, relative to the player (`:73-77`) |
| Off hand | 12 | **REMA** | same |
| Hand controls | 10 | **REMA** | grip, trigger, touch, thumbsticks for both hands (`:82-88`) |
| Head | 12 | **REMA** | height, tilt, roll, steps in the room, controller turning (`:116-124`) |
| Trackers | 36 | **REMA** | chest, thighs, ankles: **never sent** (2.3) |

Neither UZDoom 5 nor DoomXR has any of the REMA rows in its command. A search for the names in both source trees finds none.

Places are stored in sixteenths of a map unit, about 2 mm (`src/d_protocol.h:65-70`). Angles are 16-bit.

**What it costs.** A group is sent whole if anything in it changed (`src/d_protocol.cpp:286-315`). A tracked hand changes every
tic, so a VR player sends 2 flag bytes + 12 + 12 + 10 + 12 + 4 for aim = 52 bytes, plus look and walk. At 35 tics a second that
is about 2 KB a second per player, before packing. A flat player pays nothing extra.

The comment next to the head flag says 6 bytes (`src/d_protocol.h:209`). It is 12 (`:101`, `:163`). The comment is old.

### 2.2 Who fills it, who reads it

| Step | Where |
|---|---|
| Built once per tic | `G_BuildTiccmd`, ends at `src/g_game.cpp:1573` |
| Hands, head, steps, turning | `VKOpenXRDeviceMode::WriteHandCommand` (`src/common/rendering/vulkan/stereo3d/vk_openxrdevice.cpp:9038-9120`) |
| Which gun's aim is sent | the hand that fires; the main hand if both (`src/g_game.cpp:248-287`, `:1482-1500`) |
| Trigger and grip blanked while pointing at a menu | `vk_openxrdevice.cpp:9097-9112` |
| Read on every PC | `P_PlayerThink` (`src/playsim/p_user.cpp:2170-2210`) |

In single player the hands come straight from the headset at full detail. In a netgame they come from the command, even on your
own PC. One function decides: `VR_InputViaCommand()` is true whenever it is a netgame (`src/QzDoom/qzdoom_common.cpp:145-148`).
`vr_input_in_command 1` forces it on in single player, for testing.

**Walking in your room.** Your steps are added up per frame and moved into the command once per tic
(`src/QzDoom/qzdoom_common.cpp:173-192`). Every PC then moves you by the same amount (`src/playsim/p_user.cpp:2203-2210`). Your own
view runs ahead by the part not yet played, so the headset never waits (`src/QzDoom/qzdoom_common.cpp:157-171`).

**Pointing to teleport** is a separate command (`src/g_game.cpp:1404-1408`).

**Only one VR driver sends hands.** The base version does nothing (`src/common/rendering/hwrenderer/data/hw_vrmodes.h:412`) and
only the Vulkan OpenXR device replaces it (`vk_openxrdevice.h:225`). SteamVR on the OpenGL renderer does not. See `06`, section 7.

### 2.3 Body trackers: built, never used

The command has room for chest, thighs and ankles (`src/d_protocol.h:148-154`). Two pieces of evidence that nothing uses it:
- the writer says so: "trackers are their own batch and stay inert until then" (`vk_openxrdevice.cpp:9121`);
- a search of `src` finds the field only inside `d_protocol.h` and `d_protocol.cpp`. No reader, no other writer.

About 60 lines. **CUT?** It costs nothing on the wire. The avatar's own tracker support (`02`) is separate and stays on your PC.

### 2.4 REMA's own command numbers

| Number | Name | Meaning | Where |
|---|---|---|---|
| 200-202 | VR frame, benchmark header, benchmark check | demo files only, never sent | `src/d_protocol.h:320-329` |
| 210 | load state | everyone loads the host's snapshot on this tic | `:331-333` |
| 211 | add client | a late joiner enters | `:334-336` |
| 212 | remove pawn | a leaver's body goes, same tic everywhere | `:337-343` |
| 213 | map vote | | `:344-347` |
| 214 | gun seat | | `:348-351` |

Numbered far from stock's so that a merge cannot collide. The teleport command was also widened to full 32-bit places and a
"may crush" flag (`src/g_game.cpp:1404-1408`).

---

## 3. Lockstep: who sends what to whom

This is UZDoom 5's system and REMA keeps its shape.

- Guests send their commands to the host. The host sends everyone's to everyone.
- No PC runs a tic until it has every player's command for it.
- Only the host sends check numbers (`src/d_net.cpp:1928-1931`).
- `net_extratic` and `net_ticbalance` smooth delay (`src/d_net.cpp:195-196`). Stock.
- Up to 64 players on paper (`src/common/engine/i_net.h:33`), as in UZDoom 5. DoomXR had 8 (`doomxr/src/doomdef.h:67`). The most
  the tests ever run is 4.
- After every map load all wait until each PC says it is ready (`src/d_net.cpp:1005-1076`, `:1651-1698`). Stock.

In VR the network step does not read input itself, because the headset driver does (`src/d_net.cpp:1715-1720`).

Outside netgames, `sim_maxcatchup` limits how many tics a slow PC may run at once. A netgame ignores it
(`src/d_net.cpp:3800`): every tic must run.

---

## 4. Getting in: the handshake

| Step | What | Where | From |
|---|---|---|---|
| Knock | version numbers, a fingerprint per file, password | `src/d_net.cpp:2179-2205` | stock |
| Version check | three numbers must match | `src/d_net.cpp:2281` | stock + `RemaNetRevision` |
| File check | every file, in order | `src/d_net.cpp:2207-2278` | stock |
| Refusals | banned, wrong version, wrong files, full, started, wrong password | `src/common/engine/i_net.cpp:1475-1495` | stock |
| Player settings | everyone's name, colour, eye height, avatar choice | `src/d_net.cpp:2305-2314` | stock |
| Game info | map, dice seed, all shared settings, "load this" | `src/d_net.cpp:2316-2338` | stock + late join |
| GO | | `src/d_net.cpp:2533-2573` for the title lobby | stock + **REMA** |

**Version.** REMA adds `RemaNetRevision`, now 4, to the last number, so a REMA build introduces itself as 5.0.4
(`src/d_net.cpp:2168-2183`). It has not been raised since 2026-11-25. See `06`, 2.3.

**File check.** Names and sizes, not contents. See `06`, 2.6. The host may skip it with `-noverification`; not the version check
(`src/common/engine/i_net.cpp:1479-1480`).

**Password.** `net_password`, stock. It travels as plain text and is compared as plain text
(`src/common/engine/i_net.cpp:1492`). Fine against strangers wandering in. Do not reuse a real password. It is not saved.

**Kick and ban.** From the lobby screen or `kick <number>` (host only, `src/d_net.cpp:5222-5262`). A ban is by address and lasts
until the program closes (`src/common/engine/i_net.cpp:401`, `:1469-1472`).

---

## 5. The lobby

There are three ways to start, all still in the code.

| Way | How | State |
|---|---|---|
| **Title lobby** | Multiplayer menu, or `net_host`, `net_join` | The one people use. **REMA's own** |
| Boot lobby | `-host`, `-join` on the command line | Stock. The test suite uses only this one |
| Restart lobby | `mp_relaunch 1`: writes a file and restarts the program | REMA's older way, off, "kept as the fallback" (`src/common/engine/multiplayerlaunch.cpp:245-249`) |

**How the title lobby works.** The same handshake runs one step per frame while the title and menus go on
(`src/common/engine/i_net.cpp:432-459`). Before GO the title still thinks it is single player, so the lobby keeps its own copy of
"who is who" and swaps it in for each step (`:461-483`). On GO those values stay and the lobby becomes the game. Leaving undoes
everything (`:2105-2139`), so one program can host, play, leave and host again. That is also where risk R1 in `06` comes from.

**Screens.** `wadsrc/static/zscript/ui/menu/netlobbymenus.zs`, 2,079 lines: room list (`:716`), server page (`:989`), type an
address (`:1160`), password (`:1289`), host (`:1421`), mod download (`:1567`), map vote (`:1675`), connected (`:1776`), lobby
(`:1833`). `mp_classicmenu 1` brings back the old option lists (`src/d_net.cpp:2713`).

**Ready.** Each guest's ready mark rides on his "still here" packets; the host sends everyone's marks back
(`src/common/engine/i_net.cpp:342-348`). `net_start` starts with whoever is here.

**Your router.** The host asks it to open the port (`net_upnp`, on, `src/common/engine/i_upnp.cpp:39`). The file says it was only
tested where there is no such router (`:9-11`). Whether it works for the owner's friends: **not settled**.

---

## 6. Finding a room

- **At home:** a question is sent to the local network, and every host answers (`src/common/engine/i_net.cpp:1069-1085`). The
  answer holds version, players, password yes/no, map, a file fingerprint and names (`src/d_net.cpp:2751-2786`).
- **Internet:** a small text file on the web, one server a line (`src/d_net.cpp:3206-3217`). The default is the owner's own list.
  At most 64 servers (`:3260`). Each is then asked the same question.
- **Recent:** `mp_recent` keeps addresses you joined (`src/d_net.cpp:2712`).
- A row is marked "other build" or "other files" before you try (`src/d_net.cpp:2889-2892`).

There is no central server and no account. All of this is REMA's own.

---

## 7. Getting the host's mods

While someone hosts, his PC also hands out files on the same port number (`src/d_net.cpp:2973-2986`). It offers what he loaded after
the main game file and outside the engine's folder: never the game file itself (`:2944-2970`).

A guest gets the list, reuses files he already has loaded or fetched, and downloads the rest to `Documents/.../netmods`
(`src/d_net.cpp:2988-3009`; `src/common/engine/i_netfiles.cpp:3-18`). The program then starts again with those files and joins
(`src/d_net.cpp:3013-3042`). File names from the host are cleaned (`src/common/engine/i_netfiles.cpp:127-146`).

The restart is written for Windows (`src/common/engine/multiplayerlaunch.cpp:293-296`).

**What to know:**
1. **No password and no off switch.** Anyone who can reach the port and says the greeting line gets the list and the files
   (`src/common/engine/i_netfiles.cpp:170-196`). A room password does not cover it. That matters for paid or private mods.
2. "Already have it" uses the weak fingerprint (`06`, 2.6).
3. No limit on how many people may download at once: one new thread each (`src/common/engine/i_netfiles.cpp:229`).
4. A mod you load as a **folder** is not offered, and nothing says so: the host skips what it cannot open as a file
   (`src/d_net.cpp:2963-2965`). Your friends must already have it.

---

## 8. Voice

`src/d_voice.cpp` (334 lines), REMA's own. The microphone is cut into 20 ms pieces, packed with Opus, and sent straight to every
other player on the game's port (`src/d_voice.cpp:5-14`, `src/common/engine/i_net.cpp:1106-1126`). It never touches the game.

- It starts by itself in any room, title lobby included, and opens the microphone (`src/d_voice.cpp:80-83`, `:197-241`).
- **Default: open mic** with a loudness gate (`src/d_voice.cpp:37-39`). Push to talk is `voice_mode 0` plus the `+voice_talk` key.
- The lobby screen has the voice mode and a mute per player. `voice_mute <seat>` does the same.
- A frame is taken only from a player in the room, with a matching checksum (`src/common/engine/i_net.cpp:1094-1104`). It is not
  encrypted.
- Guests send to each other directly, not through the host. Two guests behind strict home routers may not hear each other
  even though the game works. **Not settled**: nothing tests it.

---

## 9. Coming in late

1. A stranger knocks on a running game and goes through the normal handshake (`src/common/engine/i_net.cpp:414-420`, `:2698-2726`).
2. When he is ready, the host saves a snapshot, `netstate.zds` (`src/d_net.cpp:5703-5717`).
3. It is sent in pieces to him **and to every guest** (`:5874-5885`): 4,000 bytes each, 8 under way, sent again after 250 ms
   (`:5575`, `:5584-5585`).
4. The host then sends two commands on one tic: load the snapshot, add this player (`:5671-5689`).
5. Everyone goes back to the snapshot. The joiner loads it as his first level and is lined up with the host's clock
   (`:5774-5833`).

With monsters on, a late joiner also sets off R0 in `06`.

One joiner at a time (`src/common/engine/i_net.cpp:2741-2743`). Only during a level, not between maps
(`src/d_net.cpp:5705`). `net_latejoin`, on, is the host's switch.

A player sees: a short stop, then everything a second or so back.

---

## 10. Noticing and repairing

### 10.1 The check

Each tic every PC makes one number per player out of the whole world, that player's place, his hands and four dice
(`src/d_net.cpp:1464-1493`). The host sends his. Guests compare (`:1347-1388`). Stock looked at the players and four dice only; the
comment tells why that was not enough (`:1414-1420`). What it sees and misses: `06`, section 5.

Cost: one pass over everything in the level, every tic, shared over cores when there are 2,048 things or more
(`src/playsim/dthinker.cpp:1551`).

### 10.2 The repair

A guest who sees a difference prints a line and asks the host (`src/d_net.cpp:1374-1381`). The host saves, sends, and everyone loads
on the same tic, as in section 9. `net_autoresync` is on. `netplay_resync` does it by hand (host). Not more often than every 10
seconds (`:5586`). It can give up for good (`06`, 2.2), and it can bring the next fault with it (`06`, 2.0).

After a load, each PC sends its own settings again where they differ (`src/g_game.cpp:3021`).

**A hole for a bad host. Fixed 2026-12-21 (`FIX_LIST.md`, 5): the name the host sends is no longer used, and the size is capped.** What it was:
the guest writes the snapshot under a name the host sends (`src/d_net.cpp:5954`, `:5978`). The name is
only put behind the save folder (`src/common/menu/savegamemanager.cpp:691-698`). Nothing removes `..`, so a hostile host can write
anywhere the guest's account can. The host also chooses the contents, and the ending: `.zds` is added only when the name has none
(`src/common/utility/cmdlib.cpp:271-283`). So he can leave a program where Windows starts it. It works from the moment the guest is let
into the lobby, before any game (`src/common/engine/i_net.cpp:1957-1961`). Only the host can do it, not another guest (`src/d_net.cpp:5947`).

The load command has the same shape (`src/d_net.cpp:4905-4909`). `netplay_load` does check for this (`:6021`); the network side does not.
Stock takes only the plain file name out of the one path it gets from the network (`src/d_net.cpp:4503`); the same call would close this. A public server list makes it worth closing first.

---

## 11. Saving and loading in a netgame

`save` works as in stock: every PC writes its own file. Loading was local only in stock, which breaks a netgame. REMA adds
**`netplay_load <name>`** for the host. It sends the host's copy round and everyone loads it on one tic
(`src/d_net.cpp:6005-6043`). Not in any menu.

Example, typed by the host: `save friday`, later `netplay_load friday`.

---

## 12. Someone leaves

- **A guest:** the host tells everyone to remove his body on one tic (`src/d_net.cpp:4857-4870`). Before that each PC removed it
  when the news arrived, a different tic on each (`src/d_protocol.h:337-343`). His holsters and grabs are wiped
  (`src/g_game.cpp:2679-2684`); his last hands are not (`06`, 2.9).
- **The host, properly:** the next player takes over (`src/d_net.cpp:2396-2439`, `:950-998`). One repair follows, on purpose.
- **The host's program dies:** "Host unexpectedly disconnected", game over (`src/common/engine/i_net.cpp:1169-1171`).
- `net_leave` goes back to the title and you can host or join again (`src/d_net.cpp:2629-2663`).

---

## 13. Between maps

**Ready.** Stock UZDoom 5: half the players ready starts a 30-second countdown; all ready goes at once
(`src/d_net.cpp:663-702`; defaults `:241-255`). It only listens for Space, mouse or pad A, which a headset has not got. REMA adds
`net_readyup` and `netplay_ready` (`src/d_net.cpp:3184`, `:5174`).

**Vote.** REMA's own (`src/d_net.cpp:3046-3161`). Next map, same map, one other, or random. 15 seconds. A tie goes to the host's
choice. Nobody votes: the normal next map. Votes are commands, so every PC counts the same. `mp_mapvote 0` turns it off.

---

## 14. The early run ("prediction")

To hide delay, your PC plays your own next moves at once, then rewinds and plays them for real when the host's word comes. This is
UZDoom 5's system (`src/playsim/p_user.cpp:2415-2570`). DoomXR did not have this version.

REMA's additions:
- the hands, head and gun angles are rewound too (`src/playsim/p_mobj.cpp:556-579`), as are torso, holsters and grabs
  (`src/playsim/p_user.cpp:2710-2713`);
- room walking runs early as well, so the drawn body is where you stand (`src/playsim/p_user.cpp:2196-2210`).

Not rewound: the last-known-hands table, the laser target, a script's one-tic button press (`06`, 2.8 and 2.9).

---

## 15. VR players and flat players together

| Question | Answer |
|---|---|
| How does the game know who is in VR? | A shared player setting, `vr_handaim`, set by your own PC (`src/g_game.cpp:1464-1476`) |
| VR player's shots | from the sent hand, without the up-down aim help (`src/d_netinfo.cpp:67-79`) |
| Flat player's shots | as in normal Doom |
| Does a flat player have hands? | No. `GetVRHand` says "not valid" |
| Crouching | A VR player can crouch by lowering his head (`src/g_game.cpp:158-200`, `:1357-1359`). It goes out as the crouch button |
| A hand pushed through a wall | The shot starts in front of the wall (`src/playsim/p_map.cpp:303-345`) |
| Scripts that turn the player | Ignored for VR players by default (`vr_noscriptturn`, `src/d_netinfo.cpp:92-98`) |

**Gun seats** (`src/playsim/p_vrgunseat.cpp`, 403 lines). You can record on your PC how a gun sits in your hand. That record is sent
to everyone as commands, four rows a tic at most (`:384-402`), so your shots leave the barrel you see. It is saved with the game
(`:233-268`).

---

## 16. Heavy mods and big packets

One tic's events must fit in one packet. A big mod list once wrote 19,708 bytes into a 14,000-byte buffer and stopped the game
(`src/d_net.cpp:2021-2024`). Two REMA fixes:
- too many events in one tic are cut at a whole command and carried to the next (`src/d_net.cpp:304-389`);
- fewer tics go in one packet when tics are heavy (`:1933-1968`, `:2021-2056`).

Nothing is dropped, only later. Also fixed: after a map load a hand that held still used to vanish, because the "what did I send last"
note was not reset on both sides (`:773-787`).

---

## 17. Tools for testing

| Tool | How to use it | Lines |
|---|---|---|
| Sync log | `+vr_synclog file.sync` writes each player's command, hands and a world number every tic (`src/playsim/p_vrsynclog.cpp:38-44`) | 256 |
| `syncdiff.py` | compares logs and names the first tic and field that differ | 66 |
| Replay file | `+vr_replay_play file.txt` feeds hands without a headset | 308 |
| Ghost | play with `ghost_record me.txt`, then start a second copy with `+ghost_play me.txt` | 338 |
| Break it on purpose | `netplay_desynctest 1` moves your own body one unit (`src/playsim/p_user.cpp:2190-2195`) | - |
| Fake room steps, fake far hand | `netplay_roomtest N`, `netplay_handtest N` (`src/g_game.cpp:120-121`) | - |
| Bad network | `netem_proxy.py`: delay, jitter, loss | 65 |

Replay files and ghosts overlap. A replay overrides only the VR part and is what the suite uses. A ghost plays a whole player and goes
through a real join. If both are on, the ghost is applied last and wins (`src/g_game.cpp:1511`, `:1567`).

---

## 18. Spectators

There are none. A search for the word finds the picture your PC draws on its flat screen in VR (`vr_spectator`,
`src/playsim/p_vrdemo.cpp:52`) and comments. You can look through another player's eyes with `spynext` and `spyprev`
(`src/g_game.cpp:1714-1726`), stock. Everyone in a room is a player.

---

## 19. Who made what

| Part | UZDoom 5 | DoomXR | REMA |
|---|---|---|---|
| Lockstep, relay, level start wait, ready vote | yes | older form | small fixes |
| Early run by save and rewind | yes | no | VR fields added |
| Password, file check, kick, ban, mute | yes | no password | version number |
| Client-only things (`SpawnClientSide`) | yes | no | - |
| Off-hand gun | no | yes | sent over the network |
| Hands, head, room steps in the command | no | no | **all** |
| Late join, self-repair, loading in a netgame | no | no | **all** |
| World check | players only | players only | **all** |
| Title lobby, room list, mod download, voice, map vote, router help | no | no | **all** |
| Gun seats, ghosts, replays, sync log, test suite | no | no | **all** |

Size: `src/d_net.cpp` is 6,043 lines against UZDoom's 3,770. `src/common/engine/i_net.cpp` is 2,801 against 1,453.

---

## 20. What each test proves

`bash tools/netplay/suite.sh`. Two to four copies on one Linux PC, no headset, hands from a file.

| Run | Players | Proves | Monsters |
|---|---|---|---|
| plain | 2 | hands, walking, shooting match | no |
| stress | 2 | a fight with 12 summoned monsters matches | yes |
| room | 3 | room walking moves you equally on all | no |
| clamp | 3 | shots through a wall start at the same place on all | no |
| netem | 2 | 80 ms delay, 20 ms jitter, 2% loss | no |
| level | 2 | map change with ready vote | no |
| load | 2 | save and `netplay_load`; holsters, torso, grabs come back | no |
| leave | 2 | a guest quits, no repair needed | no |
| latejoin | 3 | third player comes in | no |
| hostleave | 3 | host quits, the rest agree from tic 400 | no |
| four | 4 | four players | no |
| dice, diceoff | 3 | new dice on, and off, on all | yes |
| netset, netset_room | 2 | the owner's mod set; only with `NETSET=1` | first one |

The README says "thirteen scenarios" but its table leaves out `dice` and `diceoff`. It reports the last full runs as all green, and
one hand-made headset round of 4,175 matching tics on 2026-11-09. `spilltest.sh` is separate and proves section 16.

**Nothing tests:** a player who dies and comes back with monsters on; a repair or a late joiner with monsters on; starting from the title or the menus; a second game in one session; leave and come back; two PCs; two builds; Windows
with Linux; the internet and routers; voice; the mod download; the room list; passwords, kick and ban; two people in VR at once with real
headsets; a rocket from the off hand; a different setting on one PC.

---

## 21. Settings

### Shared in a netgame (the host's word)

| Name | Default | Saved? | Read by | In a menu? |
|---|---|---|---|---|
| `net_autoresync` | on | no | `src/d_net.cpp:5926` | no |
| `net_latejoin` | on | no | `src/common/engine/i_net.cpp:2700` | no |
| `mp_mapvote` | on | no | `src/d_net.cpp:3105` | not found |
| `mp_mapvote_seconds` | 15 | no | `src/d_net.cpp:3109` | not found |
| `sv_vr_shotclamp` | on | no | `src/playsim/p_map.cpp:320` | see `04` |
| `net_extratic`, `net_ticbalance`, `net_limitsaves`, `net_limitconversations`, `net_repeatableactioncooldown`, `net_disablepause`, `net_cutscene...` | stock | no | `src/d_net.cpp:195-255` | yes, `wadsrc/static/menudef.txt:4768-4776` |

### Shared per player

`vr_handaim` (set by the engine), `vr_stand_eye` 0, `vr_seated` -1, `vr_main_left` off, `vr_holster_reach` 1.0, `vr_noscriptturn` on:
`src/d_netinfo.cpp:79-98`. All but the first are saved.

### This PC only

| Name | Default | Saved? | What | In a menu? |
|---|---|---|---|---|
| `voice_enable`, `voice_mode` | on, 1 (open mic) | yes | `src/d_voice.cpp:37-38` | lobby screen |
| `voice_bitrate`, `voice_gate`, `voice_volume` | 48000, 0.02, 1.0 | yes | `:36`, `:39-40` | not found |
| `net_upnp` | on | yes | `src/common/engine/i_upnp.cpp:39` | not found |
| `net_password` | empty | no | `src/common/engine/i_net.cpp:404` | host and join screens |
| `mp_server_name`, `mp_recent`, `mp_classicmenu` | empty, empty, off | yes | `src/d_net.cpp:2711-2713` | server name on the host page |
| `mp_serverlist` | the owner's list | yes | `src/d_net.cpp:3217` | not checked |
| `mp_host_players`, `_map`, `_skill`, `_gamemode`, `_netmode` | 2, "", 3, 0, 0 | yes | `src/menu/doommenu.cpp:98-102` | yes |
| `mp_relaunch` | off | yes | `src/common/engine/multiplayerlaunch.cpp:249` | not found |

### Debug only

`net_debug_packetbudget`, `net_debug_spillbudget`, `net_statechunk`, `net_latejoin_debug`, `vr_shotclamp_debug`, `voice_testtone`,
`vr_input_in_command`, `netplay_desynctest`, `netplay_roomtest`, `netplay_handtest`, `vr_synclog`, `vr_synclog_actors`,
`vr_synclog_diag`, `vr_replay_*`, `ghost_*`. None is saved.

**`mp_host_netmode` does nothing.** The old menu offers it (`wadsrc/static/menudef.txt:2601`). Its value goes only into a `-netmode` word on
the command line of the restart lobby (`src/common/engine/multiplayerlaunch.cpp:95-96`), and nothing in `src` reads that word: the one place that
names it is the place that writes it. DoomXR had net modes; UZDoom 5 has not.

---

## 22. Lumps and script calls

No data lump belongs to netplay itself. `VRGUNSEAT` gives gun seats in a mod pack: `seat <Class> <R|L> <16 numbers>`
(`src/playsim/p_vrgunseat.cpp:287-303`).

**For mod makers.** Ask for a player's hand like this, and it is the same on every PC:

```
int ok; Vector3 at; double yaw, pitch, roll;
[ok, at, yaw, pitch, roll] = players[i].GetVRHand(0);   // 0 main hand, 1 off hand
if (ok) { /* game rules may use this */ }
```

Make a thing only one player should see like this:

```
Actor.SpawnClientSide('MyMarker', pos, NO_REPLACE);
```

Send something only one PC knows like this, and act on it in `NetworkProcess`:

```
EventHandler.SendNetworkEvent("my_event", value);
```

The menus use a script set called `NetLobby` (`src/d_net.cpp:3396-3582`, `src/d_voice.cpp:311-334`). Only the engine's own screens call
it. RS_Avatar uses one netplay feature: the network events of its fit mode (`rs_avatar/zscript/avatar/fitmode.zs:610-616`).

---

## 23. What looks wrong

Things that split the game are in `06`. The rest, most serious first.

1. **The host's mods are open to anyone, password or not** (section 7).
2. **A bad host can put any file anywhere the guest's account can write** (section 10.2). Of everything here this can do the most harm.
3. **Off-hand rockets, a friend's shots buzzing your hands, the heal buzz, host rules kept after leaving:** `06`, section 7.
4. **The microphone opens by itself.** A new player in his first room is heard before he knows. It is a choice, written down in the
   code; whether the lobby makes it clear enough was not judged.
5. **Two comments promise things that are not so:** `CopyFrom` as the rewind (`src/playsim/p_user.cpp:785-803`), and `P_ClearVRHands` being
   called on leaving (`src/playsim/p_vrhand.h:98-100`).
6. **The README's test table is short by two runs** (section 20).

---

## 24. Doubles and leftovers

| What | Size | Evidence | Verdict |
|---|---|---|---|
| Body trackers in the command | about 60 lines | section 2.3 | CUT? |
| Old world check | 19 lines, `src/d_net.cpp:1431-1449` | the call above always succeeds (`src/playsim/dthinker.cpp:1602`) | CUT? |
| Restart lobby, `mp_relaunch` | part of `multiplayerlaunch.cpp` (385 lines) | off; replaced by the title lobby. The file also holds the mod-download restart and the path into the title lobby, so not the whole file | CUT? the restart part only |
| Net mode choice, `mp_host_netmode` | about 10 lines: `src/menu/doommenu.cpp:100`, `:147`, `:285-288`, the menu line, the `-netmode` word | section 21: nothing reads it | CUT? |
| Old option menus, `mp_classicmenu` | `wadsrc/static/menudef.txt:2556-2620` | off; new screens replace them | KEEP until the new ones have been used for a while |
| `tools/netplay/session_backup_2026-11-13` | 428 KB, 87 files | nothing in the repo names the folder; it holds one evening's requests and logs | CUT? |
| `tools/netplay/compat` | 88 KB | a repaired copy of the Damnums mod, explained in its README | KEEP |
| Replay files and ghosts | 308 + 338 lines | section 17: they overlap, both used for testing | KEEP |

---

## 25. Not settled

| Question | What would settle it |
|---|---|
| Does the router help work at home? | Host once and read the console line beginning "UPnP:" |
| Do two guests hear each other over the internet? | Three people in three homes, `voice_stats` on each |
| How heavy is the check on a very big map? | `sim_hashbench` on that map |
| Does the hole in 10.2 work as read? | One test host that sends a name with `..` in it to a second PC of the owner's |
| How does the host notice a friend whose PC froze? | Read or test the time-out path; not followed here |
