# 12 — THE COMPANION: prior art, pitfalls and pro tips

> **Where this came from.** The answer to the research brief (RSQ_UBQSeries [`Companion/docs/RESEARCH_BRIEF.md`](https://github.com/presidentkoopa/RSQ_UBQSeries/blob/main/Companion/docs/RESEARCH_BRIEF.md)), written by a
> research lane and handed to the build lane by the owner as a paste on 2026-12-23 04:36. Everything down to "Appendix A"
> is as received, unedited. Appendix A is the build lane's reading of it. The build lane did not check its sources.

Thirty years of shipped companions say the build's big bets are right (follow the player's trail, teleport as a last resort, no fail state, walk-through body). What they get wrong is in the details. Hide the catch-up teleport instead of showing it with fog. Never let the companion take kills or damage the player didn't see. Give every companion shot its own fire-line check. Pick standing spots by scoring candidates, not by a fixed radius.

**Claim tags used throughout:** **[F]** read in a first-hand source (developer's own text, talk slides, source code, the mod author's own post); **[S]** reported second-hand (wiki, review, forum user, press write-up); **[I]** my inference. Unit conversions: Doom 34 map units = 1 m, 35 tics = 1 s. Source engine units are converted at 1 unit ≈ 2.54 cm, which is **[I]** (the usual Valve convention, not stated in the sources).

## TL;DR

- **Confirmed:** trail-first navigation, teleport-as-fallback, pass-through body, no death, and the 2.3 m / 1.2 m distances all match what shipped games and published proxemics research converged on. Doom's own bots learned maps from the player's walk, and every shipped companion that cannot afford to get lost (Left 4 Dead, Elizabeth, Brutal Doom's marines) teleports.
- **Change:**
  - The catch-up teleport should happen only where no one can see it, with no fog in view; Left 4 Dead and Elizabeth both teleport "when no human is looking".
  - Combat must follow Ellie's rules: equal damage per hit, but hits the player doesn't see deal nothing, and no stolen kills, which matters doubly for a scored series.
  - Every shot needs its own fire-line trace, and no splash weapons near the player.
- **Build on:**
  - Doom prior art: MBF's friend rules (stand-off distance, stay-on-lift, help-a-hurt-friend, hazard avoidance) and TDBots' stuck tricks (MIT licence).
  - Not `ScriptedMarine`'s chase logic: `A_MarineChase` is just `A_Chase` plus a chainsaw sound, and its fire functions have no friendly-fire guard. The navmesh library needs UDMF maps and offline generation, so the optional mesh tier stays optional, probably forever.

## 1. The ten changes this research makes to the design (ranked)

1. **Decision "teleport to the player" / Stage 1:** Teleport only from and to points the player cannot see. Use the most recent trail point that is out of the player's line of sight and at least ~3 m away, behind him. Make it silent and drop the teleport fog unless the player is looking; this is L4D's "when no human is looking at it" rule and Elizabeth's "quietly teleporting", adapted to a headset **[F/I]**.
2. **Stage 3 fighting:** Adopt Ellie's damage rule. Damage per hit equals the player's, but shots at enemies the player cannot see deal no damage, and the companion never lands the killing blow on an enemy the player has damaged recently or on a boss. That protects the owner's kill and combo scoring **[F/I]**.
3. **Stage 3 fighting:** Before every shot, trace from the muzzle to the target and abort if the trace passes within the player's radius plus a margin. Ban splash weapons (rocket, plasma, BFG) within splash range of the player. This copies L4D ("SurvivorBots cannot deal friendly fire… never use Molotovs") and avoids Brutal Doom's plasma-marine complaints **[F/S]**.
4. **Stage 1 following:** Replace "stop at 2.3 m" with Ellie's scored stand points.
   - **Generate:** sample candidates on a ring 1.5–3 m around the player.
   - **Score:** distance, same side as now, not in front of the player's view or fire line, not facing a wall.
   - **"Same room" check:** keep only points where the player can see both the point and a spot a little ahead of it.
   - **Movement:** walk, run and sprint bands with ±25% speed scaling so it never oscillates, and it never runs past the player **[F]**.
5. **Stage 1/2 stuck handling:** Use a progress-based stuck ladder.
   - Less than 0.5 m of progress along the trail in 2 s: sidestep or turn around (TDBots: "turn around if they've been sliding along a wall for too long").
   - After about 5 s: skip to a later trail point or graph node.
   - After about 6 s while unseen by the player: hidden teleport. The timings mirror L4D's 4.7–6.1 s teleport timers **[S/I]**.
6. **Stage 2 doors and lifts:** Use an explicit door/lift state machine: approach → press (repeatable only) → wait until the sector height says open or down → ride → wait for the top → exit. Add MBF's exception: board a lift *with* the player even when that means standing closer than the comfort distance **[F/I]**.
7. **Decision "player passes through it" / Stage 5:** Keep pass-through, but disguise it.
   - When the player is about to walk into it, sidestep at the last moment and bark (Ellie's "dodge" with a vocalisation).
   - If his head still ends up inside the body, fade it with render alpha instead of letting him see its insides **[F/I]**.
8. **Stage 3 DOWN:** Make reviving a choice, not a chore. The companion gets up on its own after a timer, and gets up sooner when what downed it dies or the player presses Use. Repeated downs in a short window lengthen the timer. That mirrors Borderlands' shrinking bleed-out, inverted because ours cannot die, plus Ellie's self-escape from grapples **[F/S/I]**.
9. **Stage 4 voice:** Use a small bark rule table, Valve's L4D-style rule database scaled down. Each category gets a cooldown and a first-time / repeat variant, and callouts fire only for enemies the player can currently see. Ellie found that warning about unseen enemies "reflected badly on Ellie's intelligence"; Brutal Doom v21 cut companion chatter by 50% **[F/S]**.
10. **Stage 5 body / Stage 1 idle:** Buy perceived intelligence cheaply.
    - Look where the player looks, and glance at the player's face for about 1–2 s, then away for 2–6 s. Never hold eye contact more than 3–5 s; 7 s reads as staring.
    - Turn toward anything the player shoots.
    - Fill downtime with idles, like Elizabeth's look-at markers with cooldowns and Ellie's idle library **[F/S]**.

## 2. Decisions in section 2 tested against the evidence

| Decision | Verdict | Evidence |
|---|---|---|
| Follow the player's trail; line graph second; nav mesh optional | **Confirmed** | The 1999 ZDoom Cajun bot needed a node table built by the player: "make sure you move around in those areas you want the bot to be able to reach" **[F]** (ZDoom news, 10 July 1999). TDBots learn the map by following the player and can dump the learned nodes as a nodelist, "updated until 2 minutes into the match" **[F]** (TDRR, ZDoom forum). The only shipped GZDoom navmesh library (zdoom-pathfinding) builds meshes offline from a UDMF `TEXTMAP` with Node.js + Recast and ships one JSON per map **[F]**, which is per-map data, exactly what this project cannot have. |
| Teleport to the player when all else fails | **Confirmed, with a change in how it is shown** | L4D: "If a SurvivorBot ever gets far out of place for any reason, it is teleported near the team when no human is looking at it" **[F]** (Mike Booth, *The AI Systems of Left 4 Dead*). GamesBeat's report on lead programmer John Abercrombie's GDC 2014 session describes "quietly teleporting Elizabeth to the player's side if they happened to get too far ahead — the better to avoid having to deal with obstacles like railings" **[F, quoted talk via GamesBeat]**. Brutal Doom's marines "can teleport next to you if you go too far or go through an obstacle that they can't cross" **[F]** (Sergeant_Mark_IV, *Brutal Friends* post). The counter-case: Naughty Dog refused to teleport Ellie except during grapples, because footsteps jump and "she's on one side of you and then suddenly she's on the other" **[F]**. Verdict: teleport, but out of sight; visible fog is the embarrassment, not the feature. |
| Player and shots pass through; never blocks a doorway | **Confirmed** | Brutal Friends: companions "won't block your movement (unless if they are in combat)" **[F]**, and BD v21 made marines no longer turn solid when attacking **[S]**. The standing BD complaint is marines that "bump in front of me and eat the bullets" **[F, user in author's thread]**, which our pass-through shots remove. HL2 shows the cost of solid allies: squads in tight hallways remain the most-cited frustration **[S]**. |
| Never presses one-shot specials, never exits, never runs map scripts | **Confirmed, with a hole to plug** | Daikatana's Mikiko opened a locked door "by pure chance" by walking on a tile **[S]**. TDBots Mk2 deliberately "activate walkover lines and get teleported by player-activated lines" **[F]**, the opposite policy. **Hole:** an ordinary monster-type actor can still trigger monster-crossable walkover lines (in Doom-format maps, notably teleport lines) and bump-open monster-usable doors just by moving, so the rule has to be enforced on movement, not only on "press" **[I, verify in engine]**. |
| Stop ~2.3 m, back away inside ~1.2 m | **Confirmed** | Hall's personal zone ends at 1.2 m and the social zone runs 1.2–3.6 m (Hall, *The Hidden Dimension*, 1966, as cited by Huang et al., CHI '22). A 2025 VR city study found a median approach distance of 3.18 units to virtual pedestrians, "aligned with the social space boundary", and Huang et al.'s HoloLens 2 study found about 1 m of personal space around virtual humans in AR **[F/S]**. 2.3 m sits mid-social-zone, and 1.2 m is exactly the personal/social boundary. For comparison, MBF friends back off from the player inside 128 units (3.76 m) **[F]**, so ours is more intimate, which suits "co-op" in VR **[I]**. |
| Never dies; goes DOWN | **Confirmed** | Daikatana is the counter-example: sidekick death meant game over, and you could not leave a level without them alive beside you **[S]**. Fable 2's dog "cannot be killed, but can become injured and ineffective, requiring healing by the player" **[S]**. Ellie escapes most grapples herself because requiring a save every time "clearly tipped us toward the 'escort quest' design" **[F]**. |
| Monsters ignore the friend until it hurts them | **Keep (contested)** | Ellie: "the only viable option was to make buddies invisible to enemy NPCs if the player was being stealthy" **[F]**. L4D bots draw normal fire because the game is about the team taking damage together **[I]**. Doom is not a stealth game. A co-op feel probably wants the companion to *occasionally* pull aggro on purpose, for example opening fire on what is chasing a low-health or DOWN player **[I]**. The engine default is a good base. |

## 3. Findings per question

### 4.1 What Doom modders have already done (priority A)

**4.1.1 `ScriptedMarine`** (GZDoom `wadsrc/static/zscript/actors/doom/scriptedmarine.zs`, read in full **[F]**)
- **Body:** Health 100, Radius 16, Height 56 (0.94 m wide, 1.65 m tall), Speed 8, PainChance 160 (62.5%), `-COUNTKILL`. The `See` state is `PLAY ABCD 4 A_MarineChase`.
- **`A_MarineChase` is `A_MarineNoise()` + `A_Chase()`.** `A_MarineLook` is `A_MarineNoise()` + `A_Look()`. So all movement, door bumping and stuck behaviour is generic `A_Chase`; there is no marine-specific navigation at all.
- **`A_M_Refire`:**
  - If the target is dead, it re-acquires most of the time: `random() < 160`, 62.5%, via `LookForPlayers(true)` and `CheckMissileRange()`.
  - Otherwise it stops if the target is out of sight, if a melee-only marine is out of melee range, or by a 4/256 (1.6%) random chance.
- **Fire functions:** `GunShot2` does 5–15 damage, with up to ±5.6° spread when `accurate` is false; the first pistol shot is accurate. Shotgun fires 7 pellets; SSG fires 20 pellets at ±11.25° horizontal and ±7.1° vertical.
- **Refire lockouts via `special1`:** shotgun 27 tics (0.77 s), railgun 50 (1.43 s), plasma 20 (0.57 s), BFG 30 (0.86 s). The SSG plays its reload sounds over 47 tics (1.34 s).
- **Developer comment above `A_M_FireMissile`:** a rocket marine "is just as likely to kill himself as he is to kill anything else with it".
- **Pain goes to `Idle`, not `See`** (`Goto Idle` after `A_Pain`). A hit marine drops back to looking before chasing again **[F]**; for a follower that reads as a stall **[I]**.
- **No friendly-fire guard:** every attack is a plain `LineAttack`/`SpawnMissile` at the target. Nothing checks whether the player stands in the line **[F]**.
- **Verdict:** borrow the numbers and the refire structure (cadence, lockouts, "accurate first shot" feel); write your own fire functions with a fire-line check. Do not build Stage 1 or 2 on `A_MarineChase` **[I]**. The forum record also shows `A_M_Refire`'s signature changed once (a state label was added), breaking old DECORATE that called it bare **[F, ZDoom bug thread]**. Wrapping your own functions insulates you from such engine-side changes **[I]**.
- **Licence:** GZDoom is GPL **[I, verify the header of the exact file in qzdoom.pk3]**. The GitHub ZDoom/gzdoom repo shows "archived by the owner on Dec 12, 2026" **[F]**, and the ZDoom wiki now refers to UZDoom **[S]**. Cite the QuestZDoom pk3 as your source of truth.

**4.1.2 MBF friends (Killough, 1998) and their ZDoom heirs**
- **Options:** `friend_distance` defaults to **128** units (3.76 m); `help_friends`, `monster_backing`, `monster_avoid_hazards` and `dog_jumping` are boolean options **[F, MBF21 options doc / PrBoom config]**.
- **What the code does** (Eternity's `p_enemy.cpp`, a direct MBF descendant **[F]**):
  - **Stand-off:** if both are friends, closer than `distfriend`, the target is *not on a lift* and the actor is *not under hazard damage*, the friend reverses direction and backs away.
  - **Stay on lift:** "Stay on a lift if target is on one" (same sector tag + `P_IsOnLift`).
  - **Hazards:** `P_IsUnderDamage` drives hazard avoidance.
  - **Dog jumping:** dogs may jump down drop-offs toward a target within **144** units (4.2 m).
  - **`P_HelpFriend`:** below 1/3 health "self-preservation rules"; otherwise it helps friends in danger.
  - **No targets:** friendly monsters "return to owner if they cannot find any targets".
- **Doom Wiki adds [S]:**
  - Friends retaliate against friendly fire with 50% chance, once.
  - They target enemies not already engaged by a healthy (more than half HP) friend.
  - They come to the aid of a friend below half HP.
  - ZDoom uses MBF's friendly monsters.
- **Copy:** the stay-on-lift exception, hazard-floor avoidance, and "return to owner when idle". **Avoid:** MBF's 3.76 m stand-off, too far for a headset partner **[I]**.

**4.1.3 Brutal Doom's allied marines** (subagent pass; source *not* readable, so no code numbers)
- **First-hand, from Sergeant_Mark_IV's *Brutal Friends* post (Doomworld) [F]:**
  - It is "a standalone version of the Brutal Marines script".
  - Companions "follow you almost everywhere, they can teleport next to you if you go too far or go through an obstacle that they can't cross".
  - They "won't block your movement (unless if they are in combat) and will never cause friendly fire".
  - Use orders them to stand still.
  - Actors: `FriendMarine1`–`5`, `Sentrybot`, `FriendDog`.
  - The teleport is a script that fires on wake-up, so map-placed companions need the AMBUSH flag.
  - Loaded with Brutal Doom, they avoid Cyberdemons, Masterminds and Barons.
- **Second-hand [S]:**
  - Use frees captured marines.
  - From v20, Use toggles follow/hold.
  - From v19, marines follow "via running/teleporting" and sometimes follow you to the next level.
  - Friendly fire against them is off, and they are immune to barrels and damaging floors.
  - v21: no longer solid when attacking; rocket backblast no longer hurts them; BFG tracers ignore them; chatter cut 50%.
  - Using a corpse revives it, apparently as an *accident* of the Use toggle (a ModDB bug report, called a v20b bug on TV Tropes).
- **Standing complaints [S]:**
  - Plasma or rocket splash hurting the player; one ModDB report says about 30% of the player's health per rocket.
  - Marines dying to the player's BFG splash.
  - Crowds of marines blocking you.
  - Being slower than the player and "getting lost".
- **Project Brutality's ally pack (PB Custom Marines) [S]:**
  - Written in ZScript with an event handler.
  - Uses *keybound* orders (guard, mobilise, teleport) instead of Use.
  - Carries allies across maps and offers configurable warp settings.
- **Baseline the owner's players expect [I]:** follow everywhere, teleport when lost, never blocks, Use = stay/follow, no friendly fire. Our design already exceeds it on blocking. Matching "Use toggles hold" is cheap and expected; Use-to-revive also matches BD muscle memory.
- **Licence:** no explicit licence found; reuse in the community is by credit and convention **[S]**. The owner should treat BD code as *not* licensed for copying.

**4.1.4 Pure-script bots for GZDoom/Zandronum**
- **TDBots (TDRR)** **[F, author posts]**:
  - **Licence:** MIT from v2 (2 May 2019).
  - **Navigation:** waypoint nodes (normal, jump, precision) plus "map learning" from following the player.
  - **Precision paths:** bots "walk when moving through a path of precision nodes, to avoid falling off".
  - **Stuck handling:** bots "turn around if they've been sliding along a wall for too long", and Mk2 bots "may now stop following nodes for a little while if they've been stuck".
  - **Jumping:** bots jump to ledges within jump height without special nodes.
  - **Doors:** the author admits the Zandronum version "can't open doors thanks to engine limitations", while the GZDoom version can "but they rarely do so".
  - Mk2 activates switches, lifts, exits and walkover lines like a real player.
  - **Status:** the thread is marked "Dead".
- **ZetaBot (Gustavo6046)** **[F/S]:**
  - Node-based A* in ZScript.
  - Node types include `NT_USE`, `NT_JUMP`, `NT_AVOID`.
  - Path validity is re-evaluated live, because "changing floor heights (doors, lifts, building stairways)" change which links are traversable. That is the key idea for Stage 2: store links, and test passability at run time.
- **Nobody found has a general, script-only lift answer.** The working pattern everywhere is "a node at the lift, wait for the floor height to match, then go" **[I]**.

**4.1.5 Nav meshes on GZDoom**
- **zdoom-pathfinding / ZNav (disasteroftheuniverse) [F]:**
  - The generator reads the `TEXTMAP` lump (UDMF only), builds a 3D model, runs Recast offline in Node.js, and stores JSON loaded via ZJSON. MIT per a fork listing **[S]**.
  - No shipped mod using it was found, and no Doom-format or batch generator.
- **Two runtime alternatives exist [S]:**
  - StefanoP85's Custom-ZDoom-PathFinding falls back to `NavMeshBuilder.Build(NavMesh, 64, 32)` at load time if no file exists.
  - An older ZScript A* builds a mesh "automatically from the level geometry" but "requires all reachable sectors to be convex polygons".
- Both are worth a read for the Stage 2 line graph, not as a mesh tier **[I]**. **Verdict:** the optional mesh tier is not worth doing for "any map" **[I]**.

**4.1.6 How the Cajun bot decided reachability**
- **Files and functions [F, headers in the GZDoom source]:**
  - `b_move.cpp`: `Roam`, `Move`, `TryWalk`, `NewChaseDir`, `CleanAhead`, `IsDangerous(sector)`.
  - `b_func.cpp`: `Reachable`, `Check_LOS`, `FakeFire`/`SafeCheckPosition` for rocket self-safety.
  - `b_think.cpp`: the think loop.
  - `b_bot.h` has a `t_active` timer: "Open door, lower lift stuff, door must open and lift must go down before bot does anything".
- **Graf Zahl:** the Cajun code is "nearly entirely on the native side" **[F]**, so it cannot be called from script, only read.
- **Copy:**
  - The `t_active` wait-state idea.
  - `IsDangerous` (damaging floors).
  - `CleanAhead` (a step test before moving).
  - The rocket self-safety simulation, which is the same idea as change 3.

### 4.2 The pitfalls everyone names (priority A)

**4.2.1 Blocking**
- **Ellie:** she does not pre-emptively move out of the way. Only "at the last second" does she play a dodge animation with a line "admonishing the player for encroaching on her personal space", which turned a frustration "into a character element" **[F]**.
- **HL2:**
  - Citizens have recorded "Let me get out of your way" lines **[F, game audio files]**.
  - Squad blocking in tight hallways is still the classic complaint **[S]**.
  - Valve added auto-summon after playtesters kept ordering squads away and forgetting them (`player_squad_autosummon_time`) **[S]**.
- **Brutal Friends:** non-blocking except in combat **[F]**.
- **Is pass-through read as cheap?** No source found says so for VR. The safe course is to hide it: sidestep first, fade only if the head intersects **[I]**.

**4.2.2 Getting lost and catching up**
- **L4D [F]:** teleport when far and unseen (Booth).
- **L4D cvars [F, Valve Developer Community]:**
  - `sb_separation_range 200` (about 5.1 m): desired spacing.
  - `sb_separation_danger_min_range 200`: "straying".
  - `sb_separation_danger_max_range 600` (about 15.2 m): "needs to be gathered back".
- **Speedrunners' measurements [S]:** a bot teleports after standing still more than 4.7 s, unseen, more than 1500 units (about 38 m) away, on a 6.1 s timer. A stuck bot uses a random 4.7–5.3 s timer.
- **Elizabeth:** quiet teleport when the player got too far ahead **[F, quoted]**.
- **Ellie:** never, except during grapples, when the camera is controlled and cannot reveal it **[F]**.
- **HL2 squads:** reportedly teleport when not looked at **[S]**.
- **Fable 2's dog:** not researched in depth.
- **Our numbers [I]:**
  - Start "hurry" at about 8 m of trail distance.
  - Arm the teleport at about 15 m (L4D's "gather back" range) *or* after about 6 s of failed progress.
  - Fire it only when the departure and arrival points both fail a line-of-sight test from the player's eye.
- **Fog [I]:** fog in view is the embarrassment. Fog out of view is pointless, except as sound; a distant teleport sound is a nice "he's coming" cue.

**4.2.3 The escort problem (Daikatana)**
- **What went wrong [S]:**
  - Sidekicks could die (game over).
  - You could not leave a level without them alive and beside you ("I can't leave without my buddy Superfly").
  - They could not reliably use stairs or ladders, got crushed in closing doors, and only healed from pickups you left them.
  - They took damage from the player.
  - Two of them doubled it all.
  - Mikiko's waypoint nodes were sparse and untested because she was added late.
  - The N64 port removed them from gameplay.
- **Lessons:**
  - DOWN, not death.
  - Never gate the exit on the companion.
  - Never let doors crush it.
  - Never make its health the player's resource **[I]**.

**4.2.4 Kill stealing and difficulty**
- **Ellie [F]:** same damage per shot as the player ("If it takes the player three shots… it should take the buddy the same number"). Hits the player won't see do zero damage. Hits land when the player "hasn't seen her shoot anyone recently" or is in danger. Fire rate was lowered "below 'realistic'" and padded with a nervous idle.
- **Ellie on overpowering [F]:** "we didn't ever want a buddy to overpower an encounter".
- **MBF [S]:** friends prefer enemies not already engaged by a healthy friend. That is the "take the ones he isn't fighting" rule.
- **For a scored series [I]:**
  - Target enemies the player is not aiming at.
  - Stop damaging an enemy the player hit in the last ~3 s.
  - Never finish bosses.
  - If the series can credit kills, credit companion kills to the player's combo.

**4.2.5 Friendly fire**
- **L4D [F]:** bots cannot deal friendly fire and never use Molotovs.
- **Brutal Doom [S]:** made marines immune to the player and fixed backblast and BFG tracers, but plasma and rocket splash on the player persisted as the top complaint.
- **`ScriptedMarine` [F]:** no guard at all.
- **Convention players accept [I]:** the companion never hurts the player; the player cannot hurt the companion. Both are already true for us on the incoming side.

**4.2.6 Enemy attention**
- See the section 2 table.
- **Ellie** made buddies invisible during stealth after reaching only "about 90%–95%" success otherwise **[F]**.
- **Recommendation [I]:** keep the engine default, and add a deliberate "draw fire" act when the player is DOWN or below about 25% health.

**4.2.7 Triggering things**
- **Evidence:** Daikatana's accidental tile-triggered door **[S]**.
- **TDBots** intentionally cross walkover lines **[F]**.
- **The hidden risk** is monster-crossable lines and bump-open doors firing from plain movement **[I]**. Test on a map with a monster-crossable teleport line and a W1 lift before trusting the "never presses" rule.

**4.2.8 Bark fatigue**
- **Valve (Ruskin, GDC 2012) [F]:** a rule database picks the most specific matching line. Lines write facts back to memory, so "the next time the robot sees a barrel, it matches the second rule". Repetition is handled by state, not just timers.
- **Ellie [F]:** big timers on everything; callouts only for enemies the player can actually see.
- **Brutal Doom [S]:** v21 cut chatter by 50% because squads "get quite noisy".
- **Proposed categories with cooldowns [I]:**

| Category | Cooldown | Notes |
|---|---|---|
| Enemy callout | 8 s | Only if visible to the player |
| Kill confirm | 20 s | 30% chance |
| Reload / out of ammo | 30 s | |
| Player hurt or low | 45 s | |
| Player killed something big | 60 s | |
| Dodge / "watch it" | 30 s | |
| Going DOWN / got up | No cooldown | Event-driven |
| Thanks for revive | No cooldown | Event-driven |
| Idle remark | 120 s+ | Only out of combat |
| Follow / hold acknowledgment | 2 s | |

- **Global rule [I]:** no two barks within 3 s; never repeat the same file twice in a row; stay silent about secrets and items the player hasn't seen.

**4.2.9 Looking stupid**
- **Ellie [F]:** "if the player doesn't see what they are doing, then it is wasted effort". A buddy next to a wall "feels unnatural". Running past the leader "appeared very forced".
- **Abercrombie [F, quoted]:** "players won't know what we're doing. They will only know what they see on the screen and hear from the speakers."
- **Fable 2 [F, Molyneux interview]:** the dog was "too good" at first; "we pulled back on it a lot, so it was less useful… but that made it a lot more endearing."
- **Most damaging visible failures [I]:** walking into walls, oscillating, standing in the line of fire, calling out ghosts, popping in.
- **Cheapest wins [I]:** look-at-what-he-looks-at, turn toward gunfire, glance back at the player, idle fidgets.

### 4.3 Following and standing (priority A)

- **Where to stand.** Ellie's follow region is "a torus around the leader". Three ray sets are cast:
  - leader → candidate (clear movement);
  - candidate → forward (not facing a wall);
  - player → the forward point (so she stays "in the same 'room'" and not on the far side of a doorway).
  - Ratings: distance, same side, enemy visibility, "not being in front of the player", spacing **[F]**.
  - Elizabeth is "goal side": ahead of the player, between him and the next goal, on screen **[F, quoted]**.
  - **For us [I]:** behind or beside in combat (out of the fire line); ahead only in Stage 4 leading. All three of Ellie's rays map directly onto ZScript line-of-sight checks and traces.
- **Trail following refinements.**
  - **Speed matching:** Ellie scales animation speed by up to 25% to avoid walk/run oscillation, and uses distance-to-urgency bands **[F]**.
  - **Corner cutting:** skip ahead to the furthest trail point that passes a movement test (`CheckMove` / trace at body width) *and* has no drop-off greater than step height along it **[I]**. TDBots' "precision nodes → walk" is the same safety idea **[F]**.
  - **Loop removal:** when a new trail point lands within ~1 body width of an older one, cut the loop between them **[I]**.
- **Stuck detection.** TDBots: wall-slide timer → turn around; stop following nodes for a while after being stuck **[F]**. L4D: about 4.7–6 s timers before teleport **[S]**. False alarms to exclude **[I]**:
  - waiting on a lift or door (`t_active`-style state);
  - intentionally holding position;
  - the player standing still.
  - Measure progress along the trail, not raw velocity.
- **Doors and lifts as smart objects.**
  - **Cajun:** a timed wait state until the door is open or the lift is down **[F]**.
  - **MBF:** stays on a lift with its target **[F]**.
  - **ZetaBot:** re-checks link passability live from floor heights **[F]**.
  - **State machine [I]:** `APPROACH_USE_LINE → PRESS (repeatable only) → WAIT_OPEN (poll ceiling/floor heights; give up after ~5 s) → TRAVERSE → (lift) WAIT_ARRIVE → EXIT`. If the player is already on the lift, skip the press and board.

### 4.4 Down, revive, and getting back up (priority B, partial)

- **Borderlands Fight For Your Life:**
  - A kill during the bleed-out grants a Second Wind.
  - Getting shot shortens the timer.
  - Re-entering FFYL soon after a Second Wind shortens the timer, stacking until real death, with a reset after some quiet time **[S]**.
  - Players report a roughly 20% cut per down and about a 5-minute reset **[S, unreliable]**.
  - The common complaint is enemies running away so no kill is possible **[S]**, so for us any enemy death nearby should count, not only a kill by the companion **[I]**.
- **Ellie** escapes most grapples herself and is then untargetable for 15–30 s. Saves are required only "intentionally and infrequently", when she is visible and reachable **[F]**.
- **Proposal [I]:**
  - DOWN lasts up to ~20 s, then the companion self-recovers.
  - It gets up at once if what downed it dies, or on the player's Use (hold ~1 s).
  - After getting up it is untargetable or ignored for ~15 s.
  - Each down within 2 minutes adds +10 s.
- **Not done:** Gears of War, Republic Commando, Call of Duty Zombies and Left 4 Dead revive timers.

### 4.5 Leading the way (priority B, partial)

- **Fable 2's breadcrumb trail was implemented as an invisible NPC** using the normal NPC navigation **[F, interview]**. The dog's job was "to try [to] lead you off the breadcrumb trail" toward treasure **[S, GDC 2008 report]**. The lesson **[I]**: a guide is just a follower whose "leader" is a goal point, so Stage 4 can reuse Stage 1's code with the target swapped.
- **Elizabeth** stays goal-side, ahead and in view **[F]**.
- **Light as guide:** Elizabeth's team added an "icon spotlight" because players missed where she pointed **[F, quoted]**. The owner's pool-of-light idea is the same instinct; making it an actor in the world respects the no-HUD limit **[I]**.
- **Not done:** Doom 3's sentry bot, Dead Space's locator, Dishonored's heart, Alan Wake, Journey, and VR pointing.

### 4.6 A companion you share a room with: VR (priority B, partial)

- **Distance:**
  - Hall's zones (*The Hidden Dimension*, 1966, as cited by Huang et al., CHI '22): intimate under 0.45 m, personal 0.45–1.2 m, social 1.2–3.6 m **[S]**.
  - A VR city study (*Virtual Reality*, 2025, 29:58) found participants "approached individuals with a median distance of 3.18 unity units aligned with the social space boundary" **[F, abstract]**.
  - Huang et al.'s HoloLens 2 study (CHI '22, 54 participants) found about 1 m of personal space around virtual humans, and a larger preferred distance when approaching male agents (p = .008) **[S]**.
  - Bailenson, Blascovich, Beall and Loomis (*Personality and Social Psychology Bulletin*, 2003) found participants "gave more personal space to virtual agents who engaged them in mutual gaze", and that people step aside when an agent approaches **[S]**.
  - A 2026 VR coaching study moved an agent from 1.25 m to 0.6 m deliberately to build rapport **[F, abstract]**.
  - **Implications [I]:** gaze and distance trade off, so look away when within ~1.5 m. A male soldier body may need slightly *more* room.
- **Gaze:**
  - Friendly gaze is 0.5–1 s per glance.
  - A responsive agent looks at the user about 2 s (1–3 s), then away about 4 s (2–6 s).
  - Holding mutual gaze 3–5 s starts to feel uncomfortable; 7 s is "commonly considered as staring" **[S, agent-gaze papers]**.
- **Hands:**
  - Arizona Sunshine 2's dog Buddy is praised for being pettable with your own hands and for responding at once to commands **[S, reviews]**.
  - **Cheapest responses [I]:**
    - wave → nod;
    - aimed at for more than 1 s → flinch and bark;
    - hand near its head → glance at the hand.
  - Tracked hand positions are readable from script; fingers and trigger are not.
- **Appearing and vanishing / passing through:** no VR-specific source found (see section 5). The rule in change 1 is inference.

### 4.7 Talks and postmortems: the rules in one place

- **Dyckhoff, "Ellie: Buddy AI in The Last of Us" (Game AI Pro 2, ch. 35)** — read in full **[F]**:
  - Stay close.
  - Scored follow positions, with the "same room" ray.
  - No short moves, and never run past the leader.
  - ±25% speed scaling.
  - Dodge at the last second with a line.
  - No teleport except in grapples.
  - Equal damage per hit, no damage the player doesn't see.
  - Big timers.
  - Callouts only for visible threats.
  - Invisible to enemies in stealth.
- **Abercrombie, Elizabeth (GDC 2014)** — press write-ups quoting the talk **[F, quoted]**:
  - Goal-side pathing, credited to team member Tim Austin, which "didn't come along until the final year of development" of a 4.5-year effort (GamesBeat).
  - Look-at markers with interest, timers and cooldowns.
  - Theatre techniques (exaggeration, blocking, spotlights).
  - Quiet teleports.
  - "simplistic solutions, clever tricks, or hacks should not be discouraged."
- **Booth, "The AI Systems of Left 4 Dead" (2009 slides)** **[F, snippet of slides]**:
  - Bots prioritise humans.
  - No friendly fire, no Molotovs.
  - Teleport when unseen.
- **Ruskin, "AI-driven Dynamic Dialog" (GDC 2012)** **[F]**: the rule database with fact memory.
- **Valve, HL2 commentary** **[F, transcript]**: squads had to "keep up with a player who often took unpredictable paths". In Episode One, sending Alyx by another route is admitted as "a crutch".

## 4. Numbers table

| Item | Value (game units) | Metres / seconds | Source (tag) | Build today |
|---|---|---|---|---|
| Companion stop distance | — | 2.3 m (≈78 u) | this brief | 2.3 m |
| Companion back-away radius | — | 1.2 m (≈41 u) | this brief | 1.2 m |
| Map units per metre / tics per second | 34 u; 35 tics | — | this brief | 34; 35 |
| MBF friend stand-off (`friend_distance`) | 128 u | 3.76 m | MBF21 options doc, Eternity source [F] | to be filled from repo |
| MBF dog jump-down target range | 144 u | 4.24 m | Eternity `p_enemy.cpp` [F] | to be filled from repo |
| MBF self-preservation threshold | health < 1/3 spawn | — | Eternity `P_HelpFriend` [F] | to be filled from repo |
| MBF help-friend threshold / retaliation | friend < 1/2 HP; 50% once | — | Doom Wiki [S] | to be filled from repo |
| ScriptedMarine body | radius 16, height 56 | 0.94 m wide, 1.65 m tall | scriptedmarine.zs [F] | to be filled from repo |
| ScriptedMarine chase cadence | speed 8 per `A_Chase`, every 4 tics | ≈2.1 m/s walking | scriptedmarine.zs [F], speed calc [I] | to be filled from repo |
| ScriptedMarine pain chance | 160/256 | 62.5% | scriptedmarine.zs [F] | to be filled from repo |
| `A_M_Refire` retarget / random stop | 160/256; 4/256 | 62.5%; 1.6% | scriptedmarine.zs [F] | to be filled from repo |
| Marine bullet damage / spread | 5–15; ±5.625° (×random) | — | scriptedmarine.zs [F] | to be filled from repo |
| Shotgun / SSG pellets | 7 / 20 | — | scriptedmarine.zs [F] | to be filled from repo |
| Refire lockouts | SG 27, rail 50, plasma 20, BFG 30 tics | 0.77 / 1.43 / 0.57 / 0.86 s | scriptedmarine.zs [F] | to be filled from repo |
| L4D desired spacing | 200 Source u | ≈5.1 m [I conv.] | Valve Dev Community cvars [F] | to be filled from repo |
| L4D "gather back" range | 600 Source u | ≈15.2 m [I conv.] | Valve Dev Community cvars [F] | to be filled from repo |
| L4D teleport conditions | still > 4.7 s, unseen, > 1500 u, 6.1 s timer | ≈38 m | Steam speedrun guide [S] | to be filled from repo |
| L4D stuck-teleport timer | 4.7–5.3 s random | — | Steam speedrun guide [S] | to be filled from repo |
| Ellie speed scaling | ±25% | — | Dyckhoff [F] | to be filled from repo |
| Ellie post-grapple untargetable | — | 15–30 s | Dyckhoff [F] | to be filled from repo |
| Ellie stealth success before cheat | — | 90–95% | Dyckhoff [F] | — |
| Ellie gifting too frequent | once a minute | 60 s | Dyckhoff [F] | — |
| TDBots map-learning window | — | first 2 min of play | TDRR [F] | — |
| Brutal Doom chatter reduction | — | −50% (v21) | Doom wiki [S] | — |
| Brutal Doom rocket marine damage to player | — | ≈30% per rocket | ModDB thread [S] | — |
| Borderlands repeated-down penalty | — | ≈−20% per down, reset ≈5 min | player forum [S, weak] | to be filled from repo |
| Hall personal / social zones | — | 0.45–1.2 m / 1.2–3.6 m | Hall 1966, via Huang et al. CHI '22 [S] | 1.2 m / 2.3 m |
| AR personal space to virtual human | — | ≈1 m | Huang et al. CHI '22 [S] | — |
| VR coach approach | — | 1.25 → 0.6 m | ACM 2026 study [F] | — |
| Friendly glance duration | — | 0.5–1 s | agent-gaze papers [S] | to be filled from repo |
| Look at user / look away | — | ≈2 s (1–3) / ≈4 s (2–6) | agent-gaze papers [S] | to be filled from repo |
| Mutual gaze discomfort / staring | — | 3–5 s / 7 s | gaze papers [S] | to be filled from repo |
| Proposed stuck test | < 0.5 m progress in 2 s | 70 tics | [I] | to be filled from repo |
| Proposed teleport arm | trail > 15 m or 6 s failed progress, unseen | ≥3 m from player, behind | [I] | to be filled from repo |
| Proposed DOWN self-recovery | — | ≈20 s, +10 s per repeat within 2 min, 15 s ignored after | [I] | to be filled from repo |

## 5. Not found / not done

- **Brutal Doom source numbers** (follow thresholds, teleport distance/timer in units and tics) were not read. Every GitHub mirror fetch failed. Next step: open the Brutal Friends zip or a BD v21 mirror and search for `A_JumpIfCloser`, `A_Warp` and teleport ACS. **No licence statement found.**
- **Republic Commando, Gears of War, Call of Duty Zombies and Left 4 Dead revive timers (4.4.2)** were not researched.
- **Guides:** Doom 3's sentry bot, Dead Space's locator, Dishonored's heart, Alan Wake and Journey light design (4.5.1–4.5.2), and VR pointing and gesture (4.5.3) were not researched.
- **VR companion talks** (Lone Echo, Half-Life: Alyx, Asgard's Wrath), VR teleport masking, and the feel of passing through a body in VR (4.6.3–4.6.5) were not found.
- **Abercrombie's talk:** not watched; there are no numeric values for Elizabeth's teleport distance or look-at timers.
- **Booth's L4D slides:** only an excerpt was read, not the full deck.
- **Game AI Pro stuck-handling chapter:** not located; stuck numbers above are from L4D and TDBots plus inference.
- **Nav mesh generator for Doom-format maps, or batch generation:** none found.
- **Engine checks still owed by the build lane [I]:**
  - whether QuestZDoom's `LookForPlayers` redirects friendly actors to enemies;
  - which line specials a FRIENDLY monster-type actor can trigger by crossing or bumping in Doom-format maps;
  - whether hitscan from a friendly actor can damage the player.

---

## Appendix A. The build lane's reading (2026-12-23 04:50)

### A.1 What the rig had already answered

| The report says | The rig (see [`11_COMPANION.md`](11_COMPANION.md) §7a) |
|---|---|
| "Hole: an ordinary monster-type actor can still trigger monster-crossable walkover lines... verify in engine" (§2) | Confirmed and already closed. An actor with none of the line-working flags still used a walk-over teleport line. The build refuses, in `WorldLinePreActivated`, anything the marine touches except a teleporter or lift that repeats |
| Monsters ignore the friend until it hurts them (§2) | Measured: an imp in plain view kept no target for 8 seconds, with and without `ISMONSTER` |
| Bump-open doors firing from plain movement (§4.2.7) | The marine carries no `CANUSEWALLS` or `CANPUSHWALLS`, and the guard would refuse a non-repeating one. A W1 lift was **not** tested |
| Engine checks still owed (§5): does `LookForPlayers` send a friendly at enemies; can a friendly's hitscan hurt the player | Not run. Both belong to Stage 3 |

### A.2 The ten changes: what the build does with each

| # | Change | Disposition |
|---|---|---|
| 1 | Catch-up teleport only where he cannot see it; no fog in view | **Next pack.** Test 1 was already built and measured with the classic fog, arriving behind him but in his line of sight. He sees that first and says whether the flash is the co-op feel or the embarrassment |
| 2 | Ellie's damage rule; no stolen kills | Stage 3, as written |
| 3 | A fire-line trace before every shot; no splash near him | Stage 3, as written |
| 4 | Scored stand points instead of a fixed stop distance | Stage 1, after he has worn Test 1. The three rays are all available to script |
| 5 | Stuck ladder at 2 s, 5 s, 6 s unseen | **Next pack.** Today's ladder is quicker (see A.3) and does not ask whether he is looking |
| 6 | A door and lift state machine; board a lift with him | Stage 2. One piece is in already: the marine rides a floor that is working under it instead of calling it stuck |
| 7 | Sidestep at the last moment; fade if his head is inside | The step back inside 1.2 m exists. The fade waits for the 3D body |
| 8 | DOWN: gets up by itself after a timer, sooner on a kill or on Use | Stage 3. It agrees with the owner's words and adds one thing he has not said: what happens when the time runs out |
| 9 | A small bark table with cooldowns | Stage 4 |
| 10 | Gaze and idle rules | The 3D body. The marine already publishes where its head wants to look |
| — | Brutal Doom's players expect Use on the marine to mean stay or follow (§4.1.3) | Add to Stage 1: cheap, and it is the muscle memory his players have |

### A.3 What the build uses today (`Companion/zscript/rsqco/`, Test 1)

| Item | Value | Metres / seconds |
|---|---|---|
| Stops this far from him, in sight | 80 u | 2.35 m |
| Starts again past | 128 u | 3.76 m |
| Steps back inside | 40 u | 1.18 m |
| A straight walk to him is tried inside (in sight, floor checked every 24 u) | 320 u | 9.4 m |
| A crumb of his trail every | 24 u | 0.7 m |
| A crumb counts as reached inside | 24 u, and 40 u of height | |
| Further than this in one tic is a teleport, not a step | 64 u | |
| Trail kept | 400 crumbs | about 280 m |
| Loop cut when he returns within | 20 u, and 24 u of height | |
| Its speed | 1.15 times his fastest recent step, never under 7 u a tic; 1.4 times that again when he is past 320 u, capped at 30 | |
| "No progress" | the goal no nearer by 8 u in 35 tics | 1 s |
| Ladder | first second: use the blocking line, or leave the straight walk for his trail; third second: catch up | 1 s, 3 s |
| Catch up at once when | farther than 1700 u; or farther than 900 u and out of sight for 105 tics; or it does not fit where it stands for 18 tics | 50 m; 26 m and 3 s; 0.5 s |
| Catch-up spots tried | 80, 112, 144 u from him, directly behind first, then every 30 degrees outward; must be within a step of his floor and in his line of sight | 2.4 to 4.2 m |
| After working a door or lift it waits | 70 tics; a moving door 35; a working floor under it for as long as it works | 2 s; 1 s |

The MBF, `ScriptedMarine`, Left 4 Dead and Ellie rows of §4 have no "build today" value: nothing of theirs is in the
build yet.

---

## Appendix B. Brutal Doom 22's helper marines, read from the pack (2026-12-23 05:15)

The owner, 05:01: "look in e:\doomwork bd22testv6 and find out how it's helper marines are dumber than ours." The
report above could not read Brutal Doom's source (§5). This appendix does.

**Source.** His own `E:\DOOMWork\1.00_brutal22test6.pk3` (159,501,678 bytes, md5 `57a61814fe96cfc20043f370eeace023`), not
in any repo: `actors/PlayerClasses/Marines.dec` (the rifle marine and its "pathfinder") and `src/AllySpawn.acs`. The
shotgun, chaingun, plasma, rocket and BFG marines, the dog and the sentry bot each have their own copy of the same
pattern and were not read line by line. **Read only. Nothing was run, and nothing is copied: no licence was found.**

### B.1 What its "path finding" is

There is none. The actor named `Marine1Pathfinder` (`Marines.dec:1712-1773`) is an invisible ghost:

| | |
|---|---|
| What starts it | the marine cannot see the player, has made a burst of about a hundred chase steps in one tic (`:313`), and is still farther than 800 units, 23.5 m (`:317-318`). The marine then deletes itself and spawns the ghost (`:328`) |
| What the ghost is | `+NOCLIP`, not shootable, radius 32, speed 20, step height 1200 and drop height 1200 |
| What it does | runs the ordinary monster chase at the player, through walls |
| How it ends | inside 150 units (4.4 m) it turns clipping back on, nudges itself forward, and if it moved it spawns a **new** `Marine_Rifle` on the spot with a teleport flash. If it did not move it goes back to flying |

So it is a teleport that takes a few seconds and arrives wherever the ghost happened to be when it came into range:
in front of the player as easily as behind. The marine that arrives is a new actor; whatever the old one was (hurt,
mid-fight) is gone, and it arrives at full health (`Health 100`, `:116`).

There is also an ACS script actually named "PathFinder" (`src/AllySpawn.acs:149-162`). It sets the caller's position
to the player's, less 32 units on each axis, with no test of the spot. No actor in the files read calls it.

### B.2 Line by line against the companion

| | Brutal Doom 22 (test 6) | RSQ Companion (Test 1) |
|---|---|---|
| Following | The monster chase aimed at the player. To make the engine chase *him*, the script switches the marine's `FRIENDLY` flag off and on every cycle (`:234`, `:262`, `:302`, and thirty more) | His own trail of positions, walked in order; a straight walk only when the floor between is checked |
| When he turns a corner | It has no memory of where he went. It loses sight, bursts, and past 800 units becomes the ghost | It walks the corner he walked |
| Its box | Radius 12, height 52; climbs steps of 52 and will not drop more than 52 (`:110-113`, `:162-163`). The player is 16, 56, steps of 24, drops anything | The player's own box and step, read from his pawn |
| Doors | The `Monster` bundle (`:119`): it bumps doors open the way a monster does, and trips whatever lines a monster can | One function; doors and lifts that repeat only; a guard refuses anything else it touches |
| Locked doors | A monster cannot open one. The ghost is the answer | Opened in his name when he holds the key; refused when he does not (rig, 3 of 3) |
| Lifts, teleporters | Whatever the monster chase stumbles into | Rides a working lift; follows through a teleporter (rig) |
| Catching up | The ghost, above: seconds late, anywhere within 4.4 m, with a flash | At once, beside him, behind him first; 3 times in 24 map-minutes on the rig |
| A new map | `SpawnForced` at his position plus 32 on each axis, no test of the spot (`AllySpawn.acs:53`) | A ring of tested spots, his own spot as the last resort |
| Use | Replaces the marine with a different "guarding" actor (`:186`) | Not built (planned: stay or follow, same actor) |
| Standing off | Waits inside 150 to 300 units, 4.4 to 8.8 m (`:240`, `:265`, `:355`) | Stops at 2.35 m, steps back inside 1.18 m |
| Dying | Dies for good. A second ghost then has to chase the player to take one off his ally count | Cannot die; DOWN is planned |

### B.3 Where Brutal Doom's marines are ahead today

The companion follows and nothing else. Theirs fight (three-round bursts, strafing while firing, `:420-505`), back away
from a Cyberdemon, Mastermind, Baron or Mancubus inside 500 units (`:511`), hand the player a clip when he is low
(`:406`), talk, come in six weapon kinds, and can be told to hold a spot. None of that is in Test 1.

### B.4 What it is onto, and how the companion goes past it

The owner, 05:06: "we want our own fucking companiuon". 05:16: "we aren't taking from brutal doom but if it's on to
something we aren't we want to be onto it more than they are, that's how being the best happens."

So: no code and no numbers from it. Each idea below is one Brutal Doom has and Test 1 does not. "Theirs" is read from
`Marines.dec` and `CapturedMarine.dec`. "Ours" is a proposal for the owner, not built, not tested.

| The idea | How theirs does it | How ours goes past it | Stage |
|---|---|---|---|
| It fights beside you | Fixed three-round bursts at whatever the monster chase picked. No test of the firing line was found in the rifle marine's script. Your bullets do it no harm (damage types zeroed, `:147-167`) but it is still shootable, so it stops them | A trace before every shot, no splash near you, your target first, it does not take your kill. It is not shootable, so your shots already pass through it | 3 |
| It knows what is too big | Backs off from four monsters by class name (`:511` and the lines above it). Any monster mod breaks the list | Judges by what the thing is (health, the damage it has just done), so it works on any mod's monsters | 3 |
| It looks after you | Drops a rifle clip when you hold under 30 (`Waits3`, `:406`). One ammo type, its own mod's | Reads the weapon in your hand and your health, on any weapon set; calls out before you run dry | 3-4 |
| It talks | A random line while waiting, one when it attacks | Lines tied to what just happened (the bark table in §3 above), with a quiet rule so it never chatters | 3 |
| You can give it an order | Use swaps it for a second, frozen actor (`RifleMarineGuarding`, speed 0, `:186`) and back | One actor, one mode. In VR you have hands: Use for stay or follow, and pointing at a spot to send it there | 2-3 |
| It looks alive while waiting | Turns to a random angle every half second or so (`Waits2`) | A 3D body with a head and hands that look at what you look at and at what is coming (Avatar, Stage 5). Nothing in Doom does this | 5 |
| You find it | Captured marines are placed in the map in place of the blur sphere; free one and it joins (`CapturedMarine.dec`) | You and it rescue each other: DOWN and revive, both ways (the owner's own idea, 03:40) | 3 |
| It comes with you to the next map | A count kept in your inventory; fresh marines are spawned on you at map start | The same marine every map, already in Test 1 | done |
| It is never left behind | The no-clip ghost (B.1) | The trail, then a catch-up you do not see happen (change 1 in the report) | 1-2 |

**What nobody has, theirs included:** it walks the way you walked; it opens a locked door with your key; it leads you
to the objective when you are lost (VUOS, Stage 4); and it has a real body in VR.
