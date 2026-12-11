<!-- Published copy of ALDERHOARD's own UNIVERSE.md. Section 5 (the layer
     contract) is replaced with a note; nothing else is changed. -->

# ELDSEAM — Universe Guide

*The universe ALDERHOARD is set in. How to build a room in this world, and have it belong.*

This is the document the README promises. It is written for someone who wants
to add a game, a room, or a creature to this world — or to lift the whole thing
and make their own. Everything here is either a rule you should follow to make
your work feel like it belongs, or a contract you must follow to make it run.

**Licence.** The world in this guide is CC0: public domain. Take it, change it,
ship it, sell it — you owe nobody anything, credit included. ALDERHOARD's own
code and art are not part of the world and are not public.

**What's what.** **ELDSEAM** is the universe. **ALDERHOARD** is the game it came
out of, at [alderhoard.com](https://alderhoard.com). **AZDARHAD** is the entity.
The canon lives in one place, `github.com/scottcovert/alderhoard-open-world`,
and if anything else disagrees with it, the repository is right. THE SPINDLE,
THE THREAD and GRISHNAK are older names for this same universe and are retired.

---

## 1. What Alderhoard is

A valley you walk, and the things in it are doors.

A wrecked ship in a wheat field, a cracked door in a cave wall, an arcade
cabinet standing where no cabinet should be — each opens into a whole other
game. More than twenty of them share one map, one save, and one story. You
leave a game the way you entered it and you are standing where the door is.

It began as a Commodore 64 game its author wrote in the 1980s. The name is his.

**The one structural idea worth stealing: a door is not a menu.**

Most collections of games are a list. You look at the list, you read the
titles, you choose. The choosing happens outside the fiction — you are a person
at a menu, deciding what to spend the next twenty minutes on.

Alderhoard has no list. To reach a game you walk to the thing it lives in and
open it. You find the wreck in the wheat before you find the game inside the
wreck. That means you meet every game as **a place you came across**, not an
option you evaluated — and when you leave it, you step back out of the same
wreck, standing in the same field.

Two things follow, and they are why the rule is worth keeping:
- **The map is the game.** Walking around is not navigation between the real
  content; it is the thing that holds the content together.
- **Every cabinet is a place before it is a genre.** You do not think "I will
  play a breakout clone now." You think "there is a cabinet in the square."

(There is a shortcut — `?g=<slug>` deep links open any space directly, for
sharing and for video. That is a side door for the owner and the audience,
not the way the world is meant to be met.)

---

## 2. The register

**Dark Tower and The OA.** Something old and patient underneath, told plainly.

- **Simple words. Never ornate.** If a sentence sounds like fantasy-novel
  narration, cut it. The world is strange; the prose is not.
- **Names are plain and short.** THE CHIMNEY. THE RIBS. TWO CATS. THE SHELF.
  A name should sound like something a working person called it, not something
  a wizard named it.
- **The uncanny arrives sideways.** Nothing announces itself as mysterious.
  A thing is wrong in a small, specific, physical way, and it is left alone.

### The plain-voice law (dialogue, lore, flavour text)

- **Vary sentence SHAPE.** The single most obvious tell of machine-written game
  text is the repeated rhythm of *flat clause, then inverted twist* — "The
  door was open. It should not have been." Once is fine. Three times is a
  signature. Mix lengths and structures deliberately.
- **Concrete over profound.** A detail beats an observation. What something
  smells like beats what it means.
- **Never explain the lore to the player.** Characters know their own world
  and do not narrate it for an audience.

### The lore law

Lore is discovered, never delivered. It arrives in fragments, out of order,
through people who have their own reasons for speaking. Nothing in the world
exists to inform the player.

---

## 3. The build law

Eight rules every room in this world follows. They are craft rules, not themes,
and they are the reason the cabinet feels the way it does.

1. **Guaranteed early competence.** The first two minutes must not fail the
   player. Whatever the room is about, it opens by letting them succeed.
2. **Low-stakes failure.** Cost time, position, progress — not a life, not a
   run, not their work. Failure should make a player lean in, not flinch.
3. **Short, complete sessions with a real ending.** Every space is finishable.
   A thing that ends is worth more than a thing that goes forever.
4. **Small persistent visible progress.** Never resettable, never wiped.
5. **No streaks. No comparison. No guilt on exit.** Leaving must cost nothing.
   A room that punishes you for stopping is a room that does not respect you.
6. **Novelty and variety.** Anything repeated stops registering. Assume every
   element has a shelf life and plan the next one.
7. **Beauty and calm are active ingredients**, not decoration.
8. **Interruptions live at boundaries.** The door in and the door out. Never
   in the middle of play.

**Tone is separate from structure.** A room may be tense, sad, frightening or
bleak and still obey all eight. Structure is how you treat the player; tone is
what the room is about. Do not flatten this world into comfort — one of its
games is a paranoid corporate thriller and it follows every rule above.

**These rules cost engagement on purpose.** Sessions that end, no streaks, a
free exit — all of it lowers the numbers a normal studio optimises. That is
the point. This is a cabinet that wants you to stop when you are done.

---

## 4. Naming laws

- **Walls built from square brick carry BLOCK or SQUARE in the name.**
  BLOCKHEAD. SQUARE ONE. The name tells you the shape before you see it.
  (Still free: THE BLOCKADE, SQUARE DEAL, CITY BLOCK, TOWN SQUARE.)
- **A name should describe the thing, not the feeling.** THE GALLERIES is a
  wall with galleries in it. THE COOPERAGE is made of barrels.
- **Do not borrow another world's proper nouns.** Take mechanics from anywhere;
  take names from nowhere. A borrowed name ties your canon to someone else's.

---

## 5. — removed from the public copy

The section that stood here is the LAYER CONTRACT: the exact interface a
cabinet uses to plug into the Alderhoard shell — which globals it may read,
what `enter()` and `exitDone()` must do, how the test hooks are shaped.

It is not published, and the reason is worth being straight about rather than
silently omitting it. **That contract is the extraction kit.** Each cabinet is
one self-contained IIFE that talks to the shell through about forty globals, so
the contract is most of what anyone would need to lift a finished game out of
Alderhoard and ship it as their own. Everything else in this guide is the
world, and the world is yours. The plumbing of one particular implementation is
not part of the world.

If you are building your own valley, you do not want our interface anyway —
you want the idea in section 1, which is free: **a door is not a menu.**

## 6. Art

- **The house style for characters is photographed toy.** Realistic glossy
  plastic figures on a green screen, shot like product photography — then
  chroma-keyed and packed into a sprite atlas. Not pixel art, not cartoon.
- **Character sheets are 2×4 grids, 8 cells, one figure, same scale
  throughout.** Row 1 is the side view facing RIGHT (the engine mirrors for
  left) plus one signature pose; row 2 is toward-camera and away.
- **Two or three cells per creature is enough.** They alternate every 16
  frames. Animation variety is not where the appeal lives.
- **Keying notes learned the hard way:** a ratio-only green test eats glossy
  black surfaces, because green screen *reflects* in them — require absolute
  green dominance too. Despill only within a few pixels of the cut edge, or
  you will drain the colour out of anything green deep inside the silhouette.
- **Light mode by default.** Dark is a deliberate choice for a specific room,
  never the house default.
- **No arrows in UI.** No spiders, anywhere, ever.

---

## 7. The cosmology, lightly

There is one entity with many faces. It appears as different things in
different games and it is never explained. Players who play everything will
notice; players who play one cabinet will not, and lose nothing.

Write toward it, never about it.

**It is called AZDARHAD, and that name is for you, not for the player.** It has
no body — only an arrangement of nine points — so there is nowhere it cannot
be, and it is not tied to a period, a planet or a genre. Scott, 2026-09-10:
*"he can show up in different visual, clue or auditory ways in space, moon,
mars, modern times, main township areas which take place at an unspecified
time, and even places like prehistoric australia."*

Three channels, and never two at once in the same appearance: the points are
**visible** in what the place is made of; or they are **a clue** in a record
somebody kept; or they are **heard** and never seen, with the ninth late or off
to the side or at the wrong pitch. Two channels together is a nudge, and a nudge
is a kind of explaining. The full page is `canon/azdarhad.md` in the
alderhoard-open-world repo.

⭐ **And the thing that connects the worlds has no name, on purpose.** It had
one and the name was withdrawn — Scott, 2026-09-10: *"let's skip having a name
for the universal engine like the spindle or the tower (which is like theft from
Stephen King)."* The structure is real and unchanged; the label is gone until a
better one turns up, and a candidate has to survive the test in
`NAMING-THE-STRUCTURE-PROMPT.md`. **Do not invent one in a game.** If a
character needs a word, let them use a local one and let the next game use a
different one — every account of this reality is shaped by whoever had the
experience, so of course the name would differ from witness to witness.

**ELDSEAM is not that name.** ELDSEAM is what builders call the universe — this
guide, the repository, the page at alderhoard.com. Since 2026-09-18 it is also
a word people in the world use, for something else: their own body of belief
about what is under everything (see the Witness Law below, point 4). It never
names the structure inside the games, and it never names the thing.

### ⭐ The Witness Law (Scott, 2026-09-18)

The rule that lets every game add to the lore without any two ever agreeing.
It is the world's oldest pattern, ours included: nobody who met the mystery has
ever come back with the same description as anyone else.

1. **There is one real thing under it all.** It is real, and it acts.
2. **Nobody sees it. Everybody sees their own thing.** A people that meets it
   comes back with the shape their own beliefs had ready. The shape is honest
   witness. It is also never the thing.
3. **No account ever matches another across a border or across an age.** Two
   neighbouring countries do not agree on what it is, and neither is wrong
   about what it saw. There is no verified, objective description anywhere, and
   a game that supplies one has broken the world.
4. **The Eldseam is the humans' word for their own interpretation** of deep
   history and the world's structure: every people's witness, melted into one
   conflicting mess. It is a body of belief, not a place and not the thing. It
   contradicts itself because it is made of witnesses who saw different faces.
5. **Belief splits.** The Eldseam has schools, sects and factions, and they
   schism. A faction is a people who settled on one face. Two factions of one
   country can disagree harder than two countries.

What it asks of a builder: show one people's version and never the true one;
let two characters in one town describe the same thing in incompatible terms
and let nobody settle it; give any place its school of the Eldseam, with a
plain local name. The faces are real objects (section 7 above). What varies is
the seeing, not the world.

### The builders who were here first

Some places in the valley were built by something else, a long time before
anyone who could write about it. You will find them under things, not on top
of them. The rule is that **you never explain them — you build them wrong and
let the room say it.**

What "wrong" means, concretely, and it is always structural:

- Ceilings too low for the span of the room they cover.
- Handholds set at heights no human reach makes sense of.
- Ramps where people would have put stairs.
- Doorways wider than they are tall.
- Load-bearing everywhere, as though weight were the main problem being
  solved.

A player who notices works out that whatever built this was heavy, and was
comfortable somewhere light. Nobody in the game ever says so. There is no
codex entry, no journal, no voice explaining the biology — **if a room needs a
paragraph to land, the room is built wrong.**

Where people came later, they came *much* later, and they bolted onto what was
already there rather than replacing it: cable runs stapled to older walls,
stencilled warnings in a language the building predates, equipment installed
by an institution that has since stopped existing. Two eras, always legible as
two, never blended.

The oldest things are frequently instruments. Something was measuring
something down there. What it was measuring is not stated, and the last
reading is usually still on the panel.

---

## 7b. ⭐ STORED, NOT BUILT — the fourth wall

Scott, 2026-09-11, unprompted and filed on purpose:

> *"one day I might decide to get all meta and fourth-wall-breaking and put
> stuff in busy tarzan etc being blunt about them being unfinished subworlds -
> straight from the screen avatar's mouth, or side characters or writing on the
> wall."*

⚠ **NOTHING IS BUILT AND NOTHING SHOULD BE.** This is on the page so it is not
lost and so nobody "helpfully" starts it. It is recorded here rather than in a
plan file because if it is ever taken up it changes what this universe IS, not
what one cabinet does — and section 2's register would have to be re-read from
the top, because a world that knows it is unfinished is a different register
from one that does not.

Three things worth knowing before anyone picks it up:

- **It has to be a decision about the whole game, not one room.** A single
  cabinet winking at the player reads as a bug in the tone. Every room does it
  or none does.
- **It is cheapest in the rooms that are actually thin**, which is the point —
  BUSY TARZAN and the other unfinished subworlds. The joke only works where the
  thing being admitted is true.
- **Three voices are named and they are not equal.** The avatar speaking is the
  biggest move and the hardest to take back; a side character saying it is
  survivable; writing on a wall is almost free and could be tried first in one
  room as a test.

**2026-11-18: the cameos are built.** Scott has broken the wall on purpose in small ways: a guy scurrying behind a tree, a guy flailing in the far paddock, and the guy on a Notice Board poster. Scott asked how it could go "meta and meta-meta". This is the ladder offered, and nothing on it is built yet:

- **Meta: the world notices the guy.**
  - Villagers gossip about him ("he's been testing that fence since Tuesday").
  - A WANTED poster of him appears.
  - The thin rooms get a sign: "the builder says Tuesday".
- **Meta-meta: the game knows how it was made and how you got here.**
  - The Notice Board shows the ad the player clicked (the `?hi=` / `a=` in the URL), with "you saw this, didn't you?".
  - The 105-year-old man from the ads wanders the valley.
  - A grumpy villager posts the real patch notes.
  - The guy gets better at hiding each visit, and the fifth time he is wearing a bush.
- **Meta-meta-meta: the game knows you know.**
  - Seen through a cabinet screen in the valley, the guy is carrying a poster of himself.
  - Real time away is noticed ("you were gone six days; he moved").
  - Once only, a villager explains the joke badly.
- **Same day, Scott's synthesis plus Juniper Dev:** the cameos are fifth-wall breaks (the maker in his world). A sixth-wall cast that acts in several cabinets, and browser-safe hijacks, are in research/FOURTH-WALL-2026-11-18.md.

## 8. If you build something

Open an issue on the repo and show us. If you make your own valley out of this,
that is the best possible outcome and you owe us nothing but the credit line.

*— alderhoard.com*
