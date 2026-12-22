# Check of 05_NETPLAY.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `5105`, 20 of 181 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 198 | `netlobbymenus.zs:716` | The room list screen | OK |
| 2 | 473 | `i_upnp.cpp:39` | `net_upnp` is on and saved | OK |
| 3 | 354 | `g_game.cpp:158-200` | Crouch by lowering your head | OK |
| 4 | 396 | `p_vrdemo.cpp:52` | Demo view setting | OK |
| 5 | 293 | `d_net.cpp:5978` | Snapshot written under the name the host sent | OK |
| 6 | 456 | `i_net.cpp:2700` | `net_latejoin` on, not saved | OK |
| 7 | 191 | `multiplayerlaunch.cpp:245-249` | Restart lobby "kept as the fallback" | OK |
| 8 | 126 | `d_protocol.h:320-329` | Commands 200-202 are for demo files only | OK |
| 9 | 350 | `g_game.cpp:1464-1476` | `vr_handaim` is set by your own PC | OK |
| 10 | 163 | `d_net.cpp:2207-2278` | File check: every file, in order | OK |
| 11 | 226 | `d_net.cpp:2944-2970` | The main game file is never offered | OK |
| 12 | 545 | `menudef.txt:2556-2620` | Old option menus | OK |
| 13 | 89 | `d_protocol.h:163` | The head takes 12 bytes, not 6 | OK |
| 14 | 531 | `p_user.cpp:785-803` | Comment promises `CopyFrom` is the rewind | OK |
| 15 | 460 | `d_net.cpp:195-255` | House rules are not saved | OK |
| 16 | 315 | `d_net.cpp:950-998` | Next player takes over as host | OK |
| 17 | 199 | `netlobbymenus.zs:1289` | Password screen | OK |
| 18 | 471 | `d_voice.cpp:37-38` | Voice is on, open mic | OK |
| 19 | 225 | `d_net.cpp:2973-2986` | Host hands out files on the same port number | OK |
| 20 | 199 | `netlobbymenus.zs:1675` | Map vote screen | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 5 | The repair "puts them back together" | Also: with monsters on, the trouble can come straight back (`06`, R0) |
| Plain words 11 | A bad host "could write a file outside the save folder" | He can put **any file anywhere your account can write**. Enough to take the PC over |
| Section 7, item 4 | - | New: a mod loaded as a folder is not offered to guests, and nothing says so (`d_net.cpp:2963-2965`) |
| Section 9 | - | New: a late joiner also sets off R0 |
| Section 10 | "It can give up for good" | Also: it can bring the next fault with it |
| Section 10.2 | A hostile host could write a file elsewhere | Also: he picks the contents and the ending; it works from the lobby; only the host can do it; stock already has the call that would close it |
| "Nothing tests" | - | Added: death and return, a repair and a late joiner, each with monsters on |
| Section 23, item 2 | Host chooses where a file lands | Host can put any file anywhere; of everything here it can do the most harm |
| Not settled | - | Added: does the hole in 10.2 work as read? |

## What I tried to break and could not

- **"Anyone who can reach the host can download his mods, password or not."** Followed the file server from the socket to the send. It never
  asks for the password or who you are (`i_netfiles.cpp:170-210`).
- **The hostile-host hole.** Looked for anything that cleans the name: the receive code, the save folder helper, the ending helper, the file
  writer. None removes `..`. Looked for a guest doing it to another guest: refused, host only (`d_net.cpp:5947`).
- **The main game file is never offered.** Read the filter (`d_net.cpp:2944-2970`). It skips the main game file and everything in the engine's folder.
- **`-netmode` does nothing.** Searched every reader. There is none.
- **VR fields go out only as commands.** Read the packing and the unpacking side by side (`d_protocol.cpp`). Order and sizes match for hands, buttons and head.
- **Late join and host handover.** The cited lines say what the report says. What the report had missed is R0.

## Not checked

Real networks: routers, UPnP, voice quality, two PCs.
