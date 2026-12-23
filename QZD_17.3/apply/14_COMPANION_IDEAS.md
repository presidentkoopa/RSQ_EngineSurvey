# 14. Companion: interaction ideas (brainstorm, 2026-12-23 05:25; what the series already has, 05:40)

The owner, 05:20: "BRAINSTORM TIME, INTERACTION IDEAS FOR OUR COMPANION WITHIN THE CONFINES OF ZDOOM. ASSIGNING
OBJECTIVES, MISSIONS, ASKING FOR THIS OR THAT FROM EACH OTHER, RELATIONSHIP BONUSES, TRUST POINTS, PLAY POOL AND AIR
HOCKEY IN THE BREAK ROOM, DRINK AT THE BAR, WATCH A FIGHT, GESTURE RECOGNITION, MORE ANIMATIONS JUMPING AND ROLLING AND
DIVING? THEIR OWN BULLET TIME?"

The goal, his words, 05:17: "Indidpently operating VR co op Doom companion". 05:16: "no one has ever done this befor.e"

**Status of everything below: ideas. Nothing is built, nothing is tested, nothing is decided.** Each one says the
trick that would make it work on stock QuestZDoom 17.3 and what it leans on.

## 0. What stock QZD gives us and what it does not

Copied from the survey and the notes beside this file, not re-opened today.

| We have | We do not have |
|---|---|
| Where his head and both hands are, every tic (`12_COMPANION_PRIOR_ART.md` §3; Avatar already uses them) | Fingers, or how far the trigger is pulled |
| Buttons, as ordinary game input | Speech: no recognition, no synthesis. Voice is recorded lines |
| Actors we move, turn and pose ourselves; sounds; dynamic lights | Tilting or shaking his view. We would not want to: it makes people sick |
| Haptics through the engine's quake path (the Wheel uses it, `07_WHEEL.md`) | 2D drawing pinned to the world. Anything it "shows" is an actor or a sound |
| Every non-transient field saved with the game; user cvars that outlive a playthrough | New sectors at run time. A room has to be in a map |
| RSQ SlowMo: slows each actor in range by hand and exempts the player (`05_SLOWMO.md`) | 35 tics a second is the physics rate. Fast toys need sub-steps |

## 0a. What the series already has (read from code, 05:30 to 05:40)

The owner, 05:24: "write all this down and check repo RSQ UBQS submod Arcadesomethign ort other for BreakRoom".
Read from RSQ_UBQSeries `main` at `a59b0b1b1`. Read only: nothing run, nothing changed. Both are other lanes' work.

### The break room is built: `ArcadeSystems/` (RSQ Arcade Systems, `pk3/RSQ_ArcadeSystems.pk3`)

A run of five maps from whatever is loaded, with the break room between them. Thirteen room maps (`maps/RSQAR00` to
`RSQAR12`). Its README says the games, the bar, the arena, pool and the bestiary "have not been run yet".

| In the room | File | What it is |
|---|---|---|
| Place your bets | `zscript/rsqas/arena.zs` | Two real monsters behind the bar's window, made to hate only each other; nobody dies; bets in gold, laid on coasters with the bartender |
| Air hockey | `hockey.zs` | Two monsters play each other until he grips a paddle; the puck is swept in small steps against moving mallets; first to seven |
| Pool | `pool.zs` | Eight ball. A 3D cue a monster walks round the table to use; his cue lies through both hands |
| The bar | `bar.zs` | Thirteen glasses, one a monster tier: take one, bring it to the mouth, tip it. A bartender, regulars, a register, stools |
| The lounge | `lounge.zs` | Couches, a table game, a jukebox with a crowd, lava lamps, plants |
| The cast | `cast.zs` | Thirty-two *people* (a monster of one color and build, a habit, a drink, a side to bet on), a dozen kinds of evening. They remember him: `RSQAS_Cast.Mood(id)`, kept in the cvar `rsqas_cast` |
| Also | `toys.zs`, `claw.zs`, `bestiary.zs`, `radio.zs`, `memcard.zs` | Punching bag, gun bench, crane, drinks machine, the binder of monsters, the radio, the memory card |

Every hand is read once a tic in one place (`RSQAS_ToyHands`, `toys.zs`) and handed to each toy.
**Nothing in `ArcadeSystems/` mentions a companion.** Every seat at every game is the player's or a monster's.

### There is a second companion: the Beacon's marine, `Gadgets/zscript/rsqga/companion.zs` (1,205 lines)

Its own header: owner 2026-12-23 00:50, "beacon is an okay idea (look at bd22testv6 for ideas on companion and behavior,
do not lift anything, i am confident we can make our own, better, with our avatars)". First commit touching the file
02:47, last 04:32. Its last three feature commits say "written, not built, not run"; whether the rest was run is not
recorded anywhere I read.

| | The Beacon's marine (Gadgets, main) | RSQ Companion (this lane, branch `companion-not-tested`) |
|---|---|---|
| How you get it | A gadget in your pocket calls it; it dies; the beacon recharges after 15 kills | Always there; cannot die yet |
| Body | RSQ Avatar's own body as four baked models: legs, torso, head, arms. Walk, back, run, dash, kneel, air | The player's sprite |
| Fights | Yes: picks what threatens you, aims, a 24-round magazine, reloads, sidesteps, takes cover when hurt, regenerates | No |
| Your shots | Hit it and hurt it (`+SHOOTABLE`, health 140) | Pass through it |
| Gestures | A fist up over the eyes: hold. An arm out, held still: go there or at that monster. A hand on its shoulder: give it a medikit. Use: hold or follow | None |
| Following | Your trail, 48 points 40 units apart; a straight trace to see if a point can be walked to | Your trail, 400 points 24 units apart, each with the line you used on the way; a floor check before any straight walk |
| Doors | `BlockingLine.Activate(self, side, SPAC_Use)` on whatever line stops it (`:680-684`) | One function; doors and lifts that repeat, nothing else |
| Other lines | `+CANUSEWALLS +ACTIVATEMCROSS` and no guard: it trips what a monster trips | A `WorldLinePreActivated` guard refuses everything but repeatable teleporters and lifts |
| Locked doors | Not handled. It is its own activator, and it holds no keys | Opened in the player's name when he holds the key (rig, 2 of 2) |
| Teleporters | Notices you jumped more than 300 units and re-appears behind you | Walks through the same line (rig, 3 of 3) |
| Left behind | Re-appears behind you, out of your view, after a count (`Rejoin`, `:215-224`) | Catch-up beside you, in view, with fog (hidden version planned) |
| In the break room | Knows it by the map's name (`RSQAR`): puts the gun down and strolls (`Calm`, `Stroll`) | Not thought about |
| On the rig | Not recorded | 24 maps for a minute each, 20 scenario runs |

Two things this lane measured that bear on its door line (N-numbers in `11_COMPANION.md` §7a): `Line.Activate` clears
a special that does not repeat, so one bump can use up a one-time door or switch for the player; and a locked door asks
the *activator's* keys, so it cannot open one.

**The plain reading:** the two are halves of one marine. Theirs has the body, the gun, the gestures and the manners.
Ours has the legs: the part that was measured on real maps and that keeps the four promises. Which one is the
companion, or how they become one, is the owner's call. Gadgets is not this lane's to edit.

## 1. Gestures: the way to talk to it with no menu

Hands are position and turn only, so gestures are *movements*, not finger shapes. Each is a small state machine over
the last second of hand positions measured from his head. Cheap: no scans, a few numbers a tic.

| Gesture | Meaning |
|---|---|
| Arm out and held, then Use | "There." Go to that spot, or that thing (a trace from the hand) |
| Hand pulled toward the head twice | Come here |
| Open hand raised and held | Hold |
| Hand swept forward past the head | Go ahead of me |
| Wave | It waves back |
| **Nod, shake the head** | **Yes and no to its questions.** Head pitch or yaw going back and forth. No button at all |
| Look at a thing for a second, then Use | "That one": focus that monster, fetch that item |
| Hands in a T | Time out: the break room (section 5) |
| Hand to brow | Salute. It salutes back, properly, once trust is high |

**Already written in the Beacon's marine (§0a):** fist up for hold, arm out for go, hand on the shoulder to heal it,
Use for hold or follow. New here: the nod and shake, come here, go ahead, the wave, the T, the salute, look-and-press.

It gestures back, and this is half the point: it points at the monster you have not seen, holds up a hand for "wait",
taps its wrist when you dawdle, shrugs when it does not know the way. That needs the 3D body (Stage 5); with the sprite
body it can only turn and bark.

## 2. Objectives and missions, both ways

**You to it**
- Point and send (above): hold this door, cover that corridor, go stand on that lift.
- "Yours": look at a monster and press. It takes that one and leaves the rest to you.
- Scout: send it through a door first. It comes back and tells you what it counted: "six, one big."
- Split up: VUOS lists the map's keys and exit. Give it one. **This breaks its third promise** (never changes the
  map's outcome) the moment it picks up a key or throws a switch, so it is gated: at low trust it walks there, marks
  the spot and calls you over; at high trust, and only when you sent it, it does the thing.
- Fetch: point at a pickup out of reach. It walks there and brings it to your hand.

**It to you**
- "Cover me": it has to open something or revive. Monsters come. You keep them off it.
- Bets: "Bet I drop more in this room." Loser hands over a clip, or buys at the bar.
- Its own wants: it sees a weapon it likes and asks for it. It asks to see a secret it noticed (a sector's secret flag
  is readable) without saying where: "something's off about this wall."
- It can say no. At low trust it will not walk into the nukage for you.

## 3. Asking for things: hand to hand

The VR thing nobody has: **things change hands by reaching.**
- Hold your open hand out toward it: it puts a medkit or a clip in it. The item appears when the two hands are within
  reach of each other.
- Hold a weapon out to it: it takes it and uses it. You arm your own partner by hand.
- Thrown: it lobs you a shell box in an arc; your hand near the arc catches it. You can throw it one back.
- It asks the same way: it holds its hand out. Ignore it and it lowers the hand, and remembers.
- Fist bump and high five after a fight: its hand comes up; yours meets it at speed; a haptic tick and a sound.
- Revive by hand: grab its hand and pull up, instead of pressing Use over it. It does the same for you.

## 4. Trust

One number, saved with the game, and a copy in a user cvar so **the relationship outlives the playthrough**. It
remembers you across WADs.

| Earned by | Lost by |
|---|---|
| Reviving it; handing it things; waiting for it at a lift | Leaving it DOWN; running off until it has to catch up |
| Keeping monsters off it while it works | Shooting through it; rockets at its feet |
| Fist bumps, salutes, a drink together | Ignoring its held-out hand; sending it somewhere it dies |
| Winning *and losing* at the table gracefully (staying for the rematch) | Walking out mid-game |

What it changes, low to high:
- How close it walks and how much it says.
- Whether it acts first: opens the door ahead, scouts unasked, shares its last medkit.
- Whether it will do map-changing things when sent (section 2).
- Paired moves (section 7) and its own bullet time (section 8).
- Its manner: it stops calling you "marine" and starts using a nickname; the salute gets sharper; it remembers
  things ("last time you left me in the slime").

No bar on screen. You read trust from how it behaves.

## 5. The break room: it exists, so the question is what the companion does there

The room, the games, the bar, the fights and the crowd are built (§0a). No seat in it is the companion's. What it
could do, each a small change in another lane's mod and so that lane's or the owner's to make:

| Place | What is there now | With the companion |
|---|---|---|
| Air hockey | Two monsters play until you grip a paddle; the one at your end steps aside | It takes the other paddle. Trust sets how hard it plays; it lets you win once and admits it. Or you two against two monsters |
| Pool | Two monsters, or you against one | It racks, plays you, chalks while you shoot, whistles at a good one |
| The fights | You bet gold with the bartender | It bets against you, always on the underdog. Loser buys |
| The bar | Thirteen glasses, regulars with habits and moods | The stool next to yours is its. Clink glasses. A drink makes it talk: the last map from its own counters |
| The cast | Thirty-two people who remember you (`Mood`) | They remember *it* too. One of the regulars cannot stand it |
| Punching bag, gun bench | Yours | It holds the bag. It turns your gun over and says something about it |
| The lounge | Monsters on the couches | It falls asleep on the couch if you take too long choosing a map |
| The two hallways | You pick the easier or the harder map | It has an opinion, and at low trust says nothing |

Trust (section 4) and the cast's `Mood` are the same idea twice. One store, or two that read each other.

Getting to the break room from a map is solved: Arcade Systems does it (`handler.zs` points a route map's exits at the
room). Outside an Arcade route there is no break room; the T gesture would only mean something on a route.

## 6. More animation: jumping, rolling, diving

The sprite marine has four walking frames and that is all. Real animation waits for the Avatar body (Stage 5), and
there it is cheap in a way sprites never are: the body is rigid pieces placed by maths, so **a move is a curve, not
drawn frames.** A roll is a path for the pelvis plus where the hands and feet reach.

- Already in the Beacon's marine: walk, back, run, dash, kneel, in the air, as baked frames of Avatar's body.
- Vault and jump: today it teleports across the gaps you jumped. Replace with an arc and a vault.
- Dive: a rocket is coming at it (a short scan for missiles headed its way). It throws itself flat.
- Roll through a closing door. Slide under a crusher with you.
- Take a knee while holding. Lean out from a corner to fire. Back to back with you when surrounded.
- Mirror: you crouch for real, it crouches.
- Recoil in its arms, a reload with its hands, a flinch when you point a gun at it.

### 6a. ZMovement 3.2.1, read 2026-12-23 07:05

The owner, 07:01, with `Gameplay_ZMovement_3.2.1.pk3` attached: "for him, waht do you think about this".
Read from the pack he attached (316 KB; code read; one rig run beside the companion). Coding: Ivory Duke. Its `Credits.ZMV`
names the games its styles copy and whose sounds it carries; **there is no licence text in the pack.**

**What it is.** A replacement player class (`PlayerClasses = "ZMovePlayer"`, 3,913 lines, ZScript `Version "3.8"`):
six ways of moving (Doom, Build, Dusk, Painkiller, Quake, Unreal Tournament) and, each behind its own switch: dash and
air dash, wall jump, wall slide, two crouch slides, double jump, **ledge grab**, a grappling hook, a landing dip.

**It cannot be put on him.** Every move is inside the player's own pawn and is fed by the player's buttons. He is not a
player. And as a player class it competes with any mod that brings its own (Brutal Doom, most weapon sets).

**On the rig:** it loads on 17.3 beside RSQ Companion with no script error; the player walked MAP01's first corridor
with it and the marine followed and fought. Its moves themselves were not tried there.

**What it is good for, for him: the recipes.** Each move is 30 to 80 lines of velocity and a few traces, already worked
out for this engine. Two examples as read:
- Ledge grab (`:3089-3194`): a trace forward at 1.2 times his height; the floor behind the wall it hits; taken when
  that floor is 0.6 to 1.2 heights up (34 to 67 units for a marine) and there is room on top; then straight up at 8 a
  tic for at most a second, and 5 forward.
- Dash (`:2852-2876`): velocity set to the dash's own, plus three quarters of a jump.

**Why he needs moves of his own, written here, not lifted:**
1. *Keeping up.* If the owner plays with this, or any movement mod, his trail goes where a step of 24 cannot: up a
   ledge of 34 to 67, across a gap, off a wall. Today the marine stalls there and takes the catch-up. With a mantle
   and a jump of his own he follows on foot. The trail already says where; it has to say how as well.
2. *The fight.* A dash sideways out of a rocket's way, a slide into cover, a dive.
3. *The look.* His limbs are solved, so a mantle is his hands on the edge and a pull, with no art to make.

**First two I would build:** the mantle (it fixes a real failure of following) and the dodge (it gives the fight life).

## 7. Paired moves (my addition)

- Breach: stand either side of a door. Nod. It opens; you go.
- Boost: it cups its hands at a ledge too high for you. Step in; up you go. Then you pull it up by the hand.
- Human shield swap: it drags you back by the collar when you are DOWN, firing with the other hand.
- Juggle: you knock one up with melee, it shoots it in the air.

## 8. Its own bullet time

RSQ SlowMo is the owner's, and it already slows each actor by hand and leaves the player alone. Leaving a second
actor alone is one more exemption. **That is a change to SlowMo, which I do not touch without his word.**

- It calls it for you: a rocket you have not seen is about to land. The world drops to slow, it shouts and points.
  Its meter, filled by its own kills; trust decides whether it spends it on you.
- Together: you both trigger inside half a second. Deeper and longer than either alone.
- Last stand: when it goes DOWN it gets its own slow seconds, firing from the floor, the same as you do.
- It moves at full speed inside *your* slow-mo, so the two of you are the only fast things in the room.

## 9. What comes first

Before any of this: **the owner says how the two marines become one** (§0a). Everything else waits on that.

Then, each needing his say and no tests implied:
1. The legs under the body: this lane's following (trail with lines, the guard, locked doors, teleporters) carrying
   the Beacon marine's body, gun and gestures.
2. The nod and shake, come here, go ahead.
3. Hand to hand: give, take, fist bump.
4. Trust, quietly, from day one; one store with the cast's `Mood`.
5. Its seat at the air hockey table and its stool at the bar.
6. Sections 6 to 8.
