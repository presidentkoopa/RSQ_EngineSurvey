# 14. Companion: interaction ideas (brainstorm, 2026-12-23 05:25)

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

## 5. The break room

A map of our own, so none of the "any map" problems apply: we author every line. Open question, needs a test with his
permission: getting there from somebody else's WAD and back to the right next map (`Level.ChangeLevel` out on the
T gesture or at a map's end, remember where to go, change back). Not checked on 17.3.

| Thing | How it works in ZDoom | Size |
|---|---|---|
| **Air hockey** | The puck is one actor we move ourselves in 2D with sub-steps. Your mallet *is* your hand: its speed goes into the puck. Its mallet is a few lines of maths. Trust sets how hard it plays; it lets you win once and admits it | Small. Best first toy |
| **Watch a fight** | Behind glass, two monsters spawned and set on each other. The engine's own infighting does the rest. You each bet a clip. It picks the underdog | Smallest |
| **The bar** | Pick up a glass (Distance Grab exists), bring it to your head and tip it. Clink: your hand to its hand. No view wobble, ever. What a drink does is *it talks*: the debrief of the last map from its own counters ("three rockets to the face on MAP07") | Small |
| **Pool** | Balls are actors; ball against ball is circle maths, sub-stepped. The cue is the line between your two hands; a push along that line is the shot | Medium. Feel is the risk at 35 tics |
| Darts, a hoop | A thrown thing takes your hand's speed at release | Small |
| Arm wrestle | Hand to hand, push against a haptic buzz | Small |
| The range | Targets, a timer, its score against yours | Small |
| Jukebox | The WAD's own music lumps | Smallest |

## 6. More animation: jumping, rolling, diving

The sprite marine has four walking frames and that is all. Real animation waits for the Avatar body (Stage 5), and
there it is cheap in a way sprites never are: the body is rigid pieces placed by maths, so **a move is a curve, not
drawn frames.** A roll is a path for the pelvis plus where the hands and feet reach.

- Vault and jump: today it teleports across the gaps you jumped. Replace with an arc and a vault.
- Dive: a rocket is coming at it (a short scan for missiles headed its way). It throws itself flat.
- Roll through a closing door. Slide under a crusher with you.
- Take a knee while holding. Lean out from a corner to fire. Back to back with you when surrounded.
- Mirror: you crouch for real, it crouches.
- Recoil in its arms, a reload with its hands, a flinch when you point a gun at it.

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

## 9. What I would build first

No tests are implied; each needs his say.

1. **Nod and shake, point and send, come here, hold.** Works on the sprite body. Changes it from a follower into
   someone you direct with your body.
2. **Hand to hand**: give, take, fist bump.
3. **Trust**, quietly, from day one, so everything after has something to hang on.
4. **The break room with the fight behind glass and air hockey.**
5. Everything in sections 6 and 7 after the 3D body.
