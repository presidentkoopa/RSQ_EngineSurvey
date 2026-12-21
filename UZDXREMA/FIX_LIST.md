# What to fix first

The bugs the survey has turned up so far, most important first. Every one was read from the code and then checked by a second
reader. **Numbers 1 to 4 were fixed on 2026-12-21**: each was first shown on the test rig in the engine without the fix. The ones
marked "Seen" have been watched happening on a test engine. The rest have not, so each fix should start with a quick test that shows the bug.

"Size" is the size of the engine change, not of the testing.

**Where the fixes stand (2026-12-21):** 1 to 4 and 15 are fixed on `main`.
The rest are open. New numbers are added at the end of their group, so the numbers never change. 32 was withdrawn: it could not happen.
20 to 48 were checked again by the session that found them, not by a second reader.

## Playing together

| # | What you would notice | Why | Size | Report |
|---|---|---|---|---|
| 1 **FIXED** | Somebody dies, comes back, and soon the game is out of step. The self-repair sets it off again | The name tag over a friend's head uses up one of the game's dice numbers, on some PCs and not others | One line. The safe way to make the tag already exists in the engine | 06, R0 |
| 2 **FIXED** | The second game of the evening starts out of step | Starting from the title does not clear what the last game left behind | Small | 06, R1 |
| 3 **FIXED** | The game says "out of sync" and never recovers | A guest asks for a repair once. Asked again within ten seconds, the host ignores it and nobody asks again | Small | 06, R2 |
| 4 **FIXED** | A friend with an old copy joins, then endless "out of sync" or a crash | The number that should refuse him was not raised when the rules changed | One number, and a habit of raising it | 06, R3 |
| 5 | **Safety:** a hostile host can write a file anywhere your account can. Also, the host's mods download without the room password | Names sent by the host are not checked | Small. Do it before playing with strangers | 05 |
| 6 | Your friend's body is drawn at your own head instead of where he stands | The drawing code places every body at this PC's eye | Medium | 02, 07 |
| 7 | Your controllers buzz when your friend shoots | The buzz asks "did a player shoot", not "did I" | Small | 01, 03 |
| 8 | Rockets from your off hand leave from your main hand online | The online path does not pass on which hand fired | Small | 06 |
| 30 | A mod's floating button works for one player and not on the other's PC, and the game goes out of step | Where a panel "is" comes from each PC's own picture. Only bites a mod that acts on it directly, not menus | A line in the modder docs, or make the question refuse outside menus | 11, §2 |
| 37 | A script that asks how big a model is gets "don't know" until your own PC has drawn it, so two players can get two answers. Alone, a holster can be the wrong size until the gun has been on screen | **Seen** on one PC. The shape is only read when it is first drawn (MD3 and MD2) | Small: read it when somebody asks | 14, §3 |
| 48 | Two hidden switches must be the same on every PC, and nothing checks (`sim_txdice`, `sim_portalplanecheck`) | Read from the code. Both start on, and neither is saved, so it takes somebody typing one at the start | Small: take the switches away and keep what they do (cut line **AI**) | 13, §3; 06, R4 |
| 46 | Two ways for a mod to read a file on your own PC (`JSONProfile...`, `Globals`) do not warn that using it in the game splits the players | Read from the code. No mod I read does it | Two lines of notes, or refuse it online | 15, §3.3 |

**What the tests showed about 1 to 4** (rig, flat screen, two players; not yet felt in a headset):

| # | Without the fix | With it |
|---|---|---|
| 1 | Out of step after the first return from death | 1,039 moments compared, no difference |
| 2 | Out of step 50 moments after the start | 427 compared, no difference |
| 3 | One repair for two faults, then split until the end | Both repaired |
| 4 | An old copy is let in when only the program differs. When the data file differs too, it was already refused, with a list of files | Refused, and told that its version is old |

Fixing them turned up five more, fixed at the same time:
- **After every repair the game wrongly believed it was still broken, and stopped checking.** The check results from just before the
  repair arrive just after it. So from the first repair on, nobody was watching. This was the larger half of number 3.
- **A guest who changed one of his own settings while waiting in the lobby changed the host's instead**, on his own PC only. The headset
  itself does this: waking up sets "aims by hand". With a flat host and a VR guest that alone splits the game.
- **Rules the host changed while people waited reached nobody** (06, R7: skill, fast monsters).
- **When the host quit while the next host's PC was behind, everybody left froze for good.** The new host's "load this" was said on a
  moment the others had already played, so only he heard it. Shown in the engine without the fixes too.
- **Nobody could join a running game from the title screen.** The host's game was saved in one folder and looked for in another.

## VR, for everyone

| # | What you would notice | Why | Size | Report |
|---|---|---|---|---|
| 9 | VR stops starting, for good | One start with the headset not ready saves "flat screen" as your setting | Small | 01, W4 |
| 10 | Stiff legs and spine | The part that bends the body waits for a second switch, `vr_bodyinfer`, which is off and in no menu. **Yours may already be on**, so you may bend while a friend stays stiff | Turn it on, after you have felt it | 02, W2 |
| 11 | Moving a hand quickly toward a wall makes you grunt and buzzes the controller | A plain wall counts as something you tried to use | Small | 04 |
| 12 | Gripping to steady a gun, or to take an item, also changes your weapon. Both grips together open the map | The grip still sends its old button | Small | 03, 04 |
| 13 | Stand up, sit down, and you are stuck crouching | Ducking is measured from the tallest you have been, which sinks slowly | Small | 01, W3 |
| 14 | A heavy gun drifts away from your hand (about 1 cm for a pistol, over 10 cm for a BFG, on paper) | Weight moves the gun and not the hand | Small to medium | 03 |
| 15 | No head or helmet in the mirror | The rule that hides your own head also applies in the mirror | Small | 02, W3 |
| 16 | The headset refresh rate setting does nothing | It looks for the feature in the wrong list. **Careful:** it defaults to 72, so a plain fix would slow 90 Hz players down | Small | 01, W1 |
| 20 | On big maps, far walls turn into a flat slab and far monsters are not there, though they can still shoot you | Three distance limits are on from the start: walls 4,000, everything that moves 2,000, decorations 1,200. They came with DoomXR | Three numbers. Pick them after a headset run with both eyes in one pass | 12, §4 |
| 21 | A very long wall vanishes while you stand next to it. A slab of ceiling, or sky, shows instead | Only the wall's two ends are measured, not the part beside you | Small, one function | 12, §4 |
| 22 | A fresh install cannot do VR, and shows none of the smoke, sparks or scars | It starts on the old drawing path (OpenGL) and not on Vulkan | One word, once SteamVR (cut line R) is decided | 01, 12 §1 |
| 44 | **A new player on a flat screen cannot walk.** W, A, S, D, E and Space do nothing and Shift fires the off-hand gun. It hits any friend who joins without a headset | **Seen**, fresh install. The starting key set is a VR one | Small: flat sessions start on the normal keys. Until then: Controls menu, Layout | 15, §2.1 |
| 38 | **You walk and run at three quarters of Doom's speed**, in VR and flat. Some long jumps may not be possible | **Seen.** REMA's default is 19. Doom's is 25, written `0x19`, so it looks like a slip | One number. If slow is what you want in VR, make it VR only | 16, §1.1 |
| 41 | Guns that push you back do not, even on a flat screen | **Seen.** The switch (VR weapon options, Recoil) starts off, and it counts for flat players too | One line: only ask it in VR | 16, §1.4 |
| 23 | Turning on "Light shadows" also puts shadows under some monsters, and "Sprite shadows: off" does not stop it | "Off" is read as "not set", and a hidden Selaco setting takes over | Small | 12, §8.3 |
| 24 | A room seen through a far-off portal has its lamps out | Light distance is measured from you, not from the portal | Small | 12, §8.1 |
| 27 | The flashlight's beam in the air jumps or vanishes when a mirror, a portal or a skybox is on screen. With both eyes in one pass, it is also wrong in the right eye | **Seen.** It is worked out again for every mirror, and the last one wins | Small: move two lines, and do it once per eye. **Do it before turning on both eyes in one pass** | 11, §1.3 |

## Mods

| # | What you would notice | Why | Size | Report |
|---|---|---|---|---|
| 35 | **The game crashes when it saves**, and when you walk through an exit, if a mod has a floating panel up. **Do this one first: it eats saves** | **Seen**, every time. One field is never given a starting value, and the save trips over it | One line | 11, §2 |
| 36 | **The game stops with an error the moment a glTF (`.glb`) model is about to be drawn** | **Seen**, every time. One loading step was never written for that format. Garry's Mod bodies miss the same step and are safe only by accident, so give it to them in the same change | A few lines | 14, §1.4 |
| 40 | **Some mods will not start.** REMA refuses any mod that has its own `Wake`, `Sleep`, `Grunt` or `PreSave` function, or a class called `CheatMenu` | **Seen.** Those names were added to the engine for Selaco, and a mod that already used one now clashes | Small: let the mod's own function win, with a warning | 16, §1.3 |
| 39 | Smoke, blood or sparks that rise slowly from the floor never leave it. A shot skimming the floor blows up early | **Seen.** "On the floor" became "within 2 units of the floor" to keep your feet planted in VR, and was given to every object | Small: only for the player | 16, §1.2 |
| 42 | On mods that build the gun from layers, moving the gun moves the wrong layer | **Seen.** `A_WeaponOffset` now moves the layer that asked | Small | 16, §1.5 |
| 43 | A rocket's launch sound runs on over the bang | It plays on a different channel, so the bang no longer replaces it | Small | 16, §1.6 |
| 45 | Some mods' own keys (reload, grenade and so on) do nothing | **Seen.** The keys come in a `DEFBINDS` list, and the setting that reads it (`cl_custombinds`) starts off | One word: on by default. It still never changes a key you already use | 15, §2.2 |
| 17 | Sounds that should change pitch or fade do not. The thud after a long fall is missing. Some mods could crash | Three sound commands get garbage. This came with DoomXR | Small. A fix for two of the three is in the RS_GeForce2 repo, `gforce2/notes/ENGINE_PATCH_soundjit_action_natives.patch`, not tried here | 09 |
| 18 | A mod's lights never come on when you play alone | The old setting name `gl_lights` answers "off" while lights are on | One word | S1 |
| 28 | A floating panel from the last map hangs in the next one | **Seen.** Nothing clears them when the map changes | One line | 11, §2 |
| 29 | The heatmap goes blank as soon as it is told to fade, and shows the last map's marks | The fade uses the time since the game started | Small, or cut it (**AC**) | 11, §3.4 |
| 33 | A monster with its own "knocked down" animation is tipped on its side as well | The rule that leaves it alone lasts one tic | Small | 10, §6 |

## Speed

| # | What | Why it matters | Size | Report |
|---|---|---|---|---|
| 19 | Everything drawn carries five times the data stock does | On a huge map in two eyes, the engine may have to stop and wait | Medium. It mostly goes away if the engine's extra glow and sweeps go, or move. Copying it is cheap (about 1 ms at 9,000 draws); running out is the danger | 08, S1, 12 §5 |
| 25 | The main drawing program is 6.7 times the size of normal Doom's | Every mod's shaders take about 7 times longer to build at start, and your card may run slower with every effect off | Medium. The parts are counted in 11 §4. Best way: a plain version for when nothing is on | 12, §7; 11, §4 |
| 26 | The engine waits for the card in 1 ms naps | Up to a millisecond lost per wait. About 4 ms a frame was recorded in all. Already job 2 of the work order | Small to medium | 12, §9.2 |
| 31 | Glowing beams make every dot on the screen check every beam | A room full of lasers gets slow. A cheaper way is built and switched off | None: compare the two in the headset (`r_beams_drawn 1`), then flip it | 11, §1.1 |
| 34 | The first shot, or the first puff of smoke, may make the picture hitch | The engine asks for up to half a gigabyte of card memory and loads the mark pictures at that moment. **Not timed** | Small: do it while the map loads | 10, §3 |
| 47 | Up to 512 MB of memory is held for nothing | The memory pools were timed at no gain, marked "stay off", then turned on in a clean-up | One word (`sim_slabs 0`), or cut line **AF** | 13, §2 |
