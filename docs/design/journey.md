# The journey: level design roadmap

2026-10-19. The campaign is rebuilt as a journey for someone who has never played: every
mechanic is met on its own easy level, practised, then mixed with what came before. We build
it a few levels at a time, playtest, and go on. **This file is the plan; `Sites.LIST` is what is
built.** Levels not yet rebuilt keep their old design (marked *old*).

Sources: `docs/research/match3-mechanic-pacing.md` (when the big games add elements, how they
teach), `docs/research/match3-goals-obstacles.md` (goal types, obstacle families),
`docs/design/obstacles.md` (our rule table).

## Rules of the road

0. **Levels are about the board, not about power-ups.** A level is a puzzle made of the
   elements met so far (obstacles, goal types, board elements); the progression is the
   elements, one new one every ~10 levels (Royal Match). Power-ups are never a level's topic:
   they are learned in play, by Mira's one-line note the first time one is made and by a tip
   on a goal card now and then (`"tip": [power-up ids..., text]`, e.g. Pulsar + Nova "draw
   through both: they merge"). 15 power-ups would never get 15 levels.
1. **One new element per level at most, on an easy level.** A new element never debuts on a hard level
   (Royal Match, Homescapes). The level right after pairs it with something known; a harder
   level 3–5 later tests it (Homescapes: Apples 51/52/54).
2. **Show, don't tell.** A new verb is taught by a guided first move: a hand draws it, the
   board around it dims, and only that move is accepted (Royal Match's first levels). Mira
   says one short line, never a paragraph. After the guided move the level is free play.
3. **Front-load, then space out.** ~8–9 new elements in the first 100 levels, one every ~10
   early on (Royal Match: Grass 4, Cupboard 11, Mailbox 21); in chapter 1 a new *verb* every
   1–2 levels, because the verbs are the game.
4. **Every level has a problem, not just a count.** Each level's goal says what to solve
   (deliver, activate, free, connect) once those exist; Collect alone only in the first
   chapter.
5. **Sawtooth.** Tension rises for ~4 levels and drops; no hard level before ~39 (Royal Match's
   first), no super-hard before ~59. Early levels are short (Candy Crush: the longest level
   is the least fun) and nearly unlosable (1.0–1.1 attempts).
6. **Small boards first.** Level 1 is 7 wide, Royal Match size (9) from level 2.
   Few colours first: 3 colours in level 1 (cascades, delight), 4 after.
8. **The first move is the game's move, and the first level has an obstacle.** Drawing a path
   is the core verb, so level 1 teaches it (a one-step swipe is just a short path; it needs
   no lesson). Royal Match meets its first obstacle, the Box, on level 1 (its wiki: "first
   appearance: Level 1"), so a level is about something from the start; Candy Crush's level 1
   is a plain colour order and its first blocker (frosting) comes on level 2.
7. **A chapter is a place.** 10 levels, ending in a reward level and a colony building.

## The elements, in the order they are met (power-ups: tips, see rule 0)

| # | Thing | Kind | Rule in one line |
|---|---|---|---|
| 1 | Draw a path | verb | hold and draw up to 4 steps: the robot swaps all the way, one move |
| 2 | Rock | obstacle | a match next to it cracks it (1–3 layers) |
| – | power-ups | tips | Pulsar, Scout drone, Nova, Black hole, combos: a tip on a goal card, Mira's note the first time |
| 4 | Thick rock | variant | two or three layers: a match per layer |
| 4b | Cave web | obstacle (floor) | under the gems; a match on top of it clears it (level 6) |
| 5 | Falling robot | verb | clear under the robot and it drops down for free |
| 6 | Nova | power-up | an L or T; push it, a 5x5 blast |
| 7 | ~~Crystal in rock~~ | dropped 2026-10-23 | the energy core (8) opens chapter 2 instead |
| 8 | Energy core + dock | goal (Deliver) | bring the core down onto the dock; the robot can push it |
| 9 | Black hole | power-up | 5 in a row; swallows the most common colour |
| 10 | Cage | obstacle (cover) | locks a gem; match that gem or hit it with a power-up |
| 11 | Generator | goal (Activate) | 2x2; matches next to it charge it |
| 12 | Teleporter | board element | end a move on one, come out of its twin; power-ups teleport too |
| 13 | Launch pad | board element | a power-up resting on it is thrown to the target |
| 14 | Belt | board element | moves a step each turn, more for matches on it |
| 15 | Connect | goal (new) | open a passage between two stations (the path genre's own goal) |
| 16 | Rescue | goal (new) | free a trapped scout bot, then bring it home (Sequence) |

## Chapter plan

### Chapter 1 · Landing (levels 1–10): rock

The chapter's element is rock, then the cave web at 6 (a floor layer cleared by a match on
top of it: Royal Match meets grass on level 4). Thick rock is a variant (crystals in rock
were dropped: not a good mechanic). Every level is free play except level 1 (the path lesson).

Rebuilt again 2026-10-26 on Royal Match's levels 6-12 (`docs/research/royal-match-level-flows.md`):
big masses (a wall, an edge, a pyramid, a plus, a carpet), and **no webs under rock** (the
user: in Royal Match nothing waits behind a box; the gems fall in from above). Budgets from the
SLOPPY bot (`lesson_design.gd rate`): intro levels ~95-100%, normal ~80-90%, the peak ~90%.

Rebuilt 2026-10-23 as Royal Match boards (the user: "the levels still don't taste like Royal
Match"; the answer was the board's shape and layout): a new silhouette every level, obstacles in
shapes (bastions, pillars, a spine, steps, a chessboard), never one big slab; an open middle to
build power-ups in, the goals at the edges and in pockets.

| L | Idea (silhouette, layout) | Goal (all of it) | Element | Tip |
|---|---|---|---|---|
| 1 | 7x9, rock on the floor and in the corners, 3 colours | 15 rock | **path + rock** (guided) | – |
| 2 | **wall** (RM 6): the bottom half is a wall of rock, the gems in a 5-wide well cut into it; the well widens as it breaks | 61 rock | | Pulsar |
| 3 | **edges** (RM 7): rock down the left edge, a step top-right, a thick 3x3 block bottom-right | 26 rock | **thick rock** (banner) | – |
| 4 | **pyramid** (RM 8): an upside-down pyramid of rock, the board narrowing with it to a 1-wide tip | 26 rock | | Scout drone |
| 5 | **plus** (RM 12): a rock plus splits the board in four; the two rooms below start empty | 17 rock | empty rooms (`-`) | Nova |
| 6 | **four gardens**: four 3x3 patches of web around an open cross | 36 webs | **cave web** (banner) | – |
| 7 | **notched carpet** (RM 10): webs nearly everywhere, notches top and bottom | 59 webs | | – |
| 8 | **split** (RM 11): a bedrock gap; webs on the left, rock stairs on the right over an empty room; they meet at the bottom | 28 webs + 14 rock | web + rock | combo |
| 9 | **garden cross** (RM 12), the small peak: a thick plus; the rooms below start empty with webs on their floor | 32 webs + 17 rock | | drone + Pulsar |
| 10 | **starfall**: a plus-shaped show board, thick webs everywhere, power-ups waiting | 54 webs | reward | Black hole |

**Level 1's path, swipe by swipe** (playtest, 2026-11-10: players swiped like in any match-3,
the lesson refused every swipe without a word, and after ~10 tries they thought the game was
broken). While a lesson shows the hand's move: a swipe the hand's way draws one step of it and
the path stays drawn when the finger lifts (BoardView `_parked`), the next swipe or drag goes on
from there, and the whole move plays as one move once it is complete. A lift that gets nowhere
shows "Keep your finger DOWN and follow the hand!" and the hand starts again at once, from
where the path stands. The route stays on the board as moving dots with a ring on its end.

**Full clear** (the user, 2026-10-23): a level's goals are every obstacle on its board, all of
it; clearing part of the rock means nothing. `tests/run_tests.gd` (`_test_full_clear_goals`)
checks it for levels 1..`Sites.JOURNEY_BUILT`.

**Nothing behind the rock** (the user, 2026-10-26; Royal Match's boxes, our notes on its level
38): a broken rock leaves its cell empty and the gems above fall into it (`Board._damage_rock`,
fall mode). Before, a gem of a random colour popped up in its place.

**Refill shapes** (since diagonal fill): new gems fall in only where a column opens to the sky;
under rock a cell fills diagonally from a neighbour column, or stays empty. So a rock run of 3
or more over open cells leaves a dead pocket under its middle: rock stands on the floor (pillars,
steps, frames), hangs as stairs that narrow downward, or sits in a chessboard.
`_test_refill_shapes` checks that every open cell of a journey level is fed from the sky, straight
or diagonally.

**Board evolution** (the user, 2026-10-20, with Royal Match screenshots): most of the board
starts **full of obstacles** (blocks of rock, rock over webs), and the gems only have a small
area: a strip, a frame, a corridor. Every obstacle broken gives a cell back to the gems, so the
playable area grows move by move: cramped → struggle → break through → relief → power (more
room, bigger combos, more power-ups, more breaking: a positive loop). It is not shading or
locked rooms; the obstacles themselves are the closed map. Design the board at moves 5, 10 and
15, and measure it: `tools/lesson_design.gd -- evolve <id>` prints the share of the board the
robot can reach then (targets: about 25-50% at the start, 70% by move 5-10, 85-95% by 15).
The goals are the obstacles (36 rock, 25 buried webs), not gems.

**Flow** (the user, 2026-10-20: "Royal Match levels have a flow: start top-left, break layers
of rock bottom-right, the grass beyond it"): the robot can't walk through rock, so a board cut
into rooms by rock walls and bedrock has an order of play built in: the robot works in its
room, breaks a gate (thick rock) to reach the next, and the goals wait in the farthest room;
power-ups built early can be sent ahead (beams through rock, drones over walls). A rock floor
that breaks pours the room above into the one below. Not bands across an open board.

Levels are designed with the checklist in `docs/research/royal-match-level-design.md` §6: one
idea in one sentence, a new silhouette each level, goals at the edges or in pockets, an open
"workshop" in the middle for power-ups, obstacles in lines and shapes (never scatter), an order
of play (shield, then goal), and the last goals in the hardest spot.

### Chapter 2 · The Shaft (11–20): Deliver

Crystals are dropped from the journey (the user, 2026-10-23: "not a good mechanic"); old levels
past the journey still have them until they are rebuilt. Following the pacing research (Royal
Match: Box 1, Grass 4, Cupboard 11), chapter 1 keeps two elements and the third, the energy
core, opens chapter 2.

| L | Idea (silhouette, layout) | Goal (all of it) | Element | Tip |
|---|---|---|---|---|
| 11 | **plug**: a funnel, its spout plugged with thick rock; one core at the top | 1 core + 2 rock | **energy core** (banner, spotlight) | – |
| 12 | **ledges**: two cores stuck on bedrock ledges at the sides; walk the robot into one (they swap) to drag it off; a thick cap on each dock | 2 cores + 10 rock | core + rock; the robot drags | Mira's line |
| 13 | **two rooms** (RM 38): the core in a top room with a thick rock floor; the room below starts empty and fills when the floor breaks | 1 core + 9 rock | empty room (`-`) | – |
| 14 | **backbone** (RM 18), a breather: a thick rock spine down the middle, thin rock shields beside it; nothing under the rock | 14 rock | | – |
| 15 | **the room** (RM 23): an L; the robot in the open tower, the room packed with rock, the core on top of it in the corner, its dock below | 1 core + 22 rock | | – |

Designed from the frame-by-frame study (`docs/research/royal-match-level-flows.md`): two acts
(shield, then goal), the last goal in the hardest spot, shapes that read at once, a board that
grows (an empty room under a wall).

**Split boards** (2026-10-23): bedrock is only where the board has no cell, so a piece falls
through a gap to the part below (`Board._fall_straight`); rock still stops it. Islands, rings,
decks and split columns are all possible now (a cell under a gap is fed from above it). A
cell coded `-` starts empty (a room waiting for its wall to break).
A core never appears out of nowhere (the user: a new one dropping in after each delivery "makes
no sense"): every core is on the board from the start.

Core levels have no webs: Candy Crush kept its ingredients and jelly on separate boards until
level 1688. A core is seen landing on its dock (a fall step), then delivered in a step of its own.

Next: 14 practice · 15 **cage** · 16 cores held up by cages (prototype Core run) · 17 practice ·
18 normal+ · 19 mix · 20 reward + building.

### Chapter 3 · The Power Plant (21–30): Activate
21 **generator** (one, open board) · 22 two generators + rock · 23 generators + cages ·
25 **teleporter** · 26 teleporter + core · 27–29 mixes (prototype Power grid) · 30 reward.

### Chapter 4 · The Launch Bay (31–40): moving things
31 **launch pad** · 33 pad + generator · 35 **belt** · 37 belt + core · **39 first hard** ·
40 reward.

### Chapter 5 · The Relay (41–50): Connect
41 **Connect** · 45 hard · 49 super-hard? (Royal Match's first super-hard is 59) · 50 reward.

### Chapter 6 (51–60): Rescue
51 **Rescue** · then mixes. From here one new element per ~10 levels, then ~20.

## How we build a level

The loop, three levels at a time: build, measure, play on a phone, then the next three.

1. **Write its row here first**: what it teaches (one new thing at most), the goal (a problem,
   not just a count, once the goal types exist), the board size and colours.
2. **A guided level** (it teaches something new): hand-place the opening (`"ore"` rows, codes
   F C L R) around the move the hand shows (`"guide"` in Mira's line: the cells from the
   robot on; only that move is accepted, the rest of the board dims). Design the move so it
   shows the new thing at its best: two lines at once, a line under the obstacle, a power-up
   firing down a whole column.
3. **Pick the seed** (what falls in) so the guided move ends in a cascade and makes no
   power-up before its time:
   `godot --headless --path . -s res://tools/lesson_design.gd -- scan <id> <moves> [specials=N] [rocks=N]`.
   An opening never holds a ready-made line or 2x2 square (the tests check it).
4. **Check it move by move**: `tools/lesson_probe.gd -- <id> <moves...>` prints the board.
5. **Measure**: `lesson_design.gd -- rate <id> <moves>`: 40 games of the SLOPPY path bot.
   It plays paths like an expert (it weighs ~160 paths a move), so people need more moves:
   targets for its **median**: level 1 about 4–5 moves, early levels about 7, never lost (40/40
   with the budget at least 2x its worst game). Free-play levels (no guide) use fresh boards
   each attempt; tier "intro" ≈ 92% first-try clears for people.
   **The SLOPPY bot flatters a level** (2026-11-10): it plays every path out, cascades and all,
   which no one does. On the old 9-wide L2 it cleared 40/40 in a median 12 of 22 moves, while a
   bot drawing any path that matches (closer to a person) cleared 5/40. So early levels keep
   the gems in a small area wrapped in the goal (Royal Match L4, L6–L8): every match then hits
   the goal and a careless move is nearly as good as the best one. The well in L2 took that
   bot from 5/40 to 28/40 at the same budget (goal still 45). With the goal at all 61 rocks the
   tail is the problem: that bot does not aim at the last rocks, so it stays near 18/40 at 30
   moves while the top-10 bot clears 36/40; people sit in between. Shorter paths do not help:
   path_max 3 cut every bot's clears.
6. **Record the solution** (`lesson_design.gd -- solve <id> <moves>`) in `tests/run_tests.gd`
   (TUTORIAL_SOLUTIONS, one path per entry); the tests replay it and check that the hand's
   moves are the solution's first moves.
7. **Play it on a phone**: Settings > Dev mode on, then Dig lists every level (and the
   prototypes); lessons replay Mira every time in dev mode.

## Decisions so far (2026-10-19, with the user)

- **Paths are the game.** No swipe lesson: a one-step drag is just a short path. Level 1
  teaches drawing a path.
- **The first obstacle on level 1** (Royal Match's Box is on its level 1): rock, cracked by a
  match next to it. Level 3 brings its variant, thick rock; layers read by shade (darker =
  thicker), never by counters or dots on the board.
- **Guided moves are Royal Match's**: a hand draws the move in a loop, the board dims around
  it, only that move works. One short Mira line, never a paragraph.
- **Goal types beyond Collect** (`docs/design/obstacles.md`): Excavate, Deliver (energy core
  onto a dock), Activate (generators), and later Connect (our genre's own, rare elsewhere)
  and Rescue. Prototypes 7 Power grid and 8 Core run were the reference ("very much liked").
- **Crystals in rock are not a new mechanic** (the user caught it): breaking rock is known; a
  new element must bring a new interaction. The cave web (a floor layer, grass's role) is the
  chapter's second element; it grows into a family: thick web, then a spider nest that
  re-spins webs (a spreader, Royal Match's bush / Soda's chocolate).
- **No level teaches a power-up** (the user, firmly): power-ups come through tips and Mira's
  first-time note; levels are built around the board's elements.
- **Power-ups** (`docs/design/powerups.md`): Pulsar (4 in a row, twin beams), Nova (L/T,
  5x5), Black hole (5 in a row, the most common colour), Scout drone (2x2, flies to the most
  useful cell, not the nearest, gliding so the player sees where it goes). Power-ups chain;
  a path that drags two or more merges them (pair table; three doubled; four = Big Bang).
  Chains rattle off ~0.12 s apart: a long chain must not drag.
- **Animation polish comes in its own pass later**; rules first. The view never holds rules
  (`Board.preview_path`), so polishing it can't break the game.

## Built so far

- 2026-10-19 (second pass, after the first playtest discussion): the swipe lesson is gone (paths
  are the game; a swipe is a short path), level 1 teaches the path and meets rock, level 2 is
  the Drill, level 3 practises thick rock. Old table below is the first pass.
- 2026-10-19: levels 1–3. Tutorial tools: a guided move with a hand and a spotlight (`"guide"`
  in a script line: only that move is accepted, a drawn path stays on its rail), paths locked
  per level (`"path_max"`), the `path` event for Mira's lines, `"explains"` so a special taught
  by a lesson gets no second note. All three are hand-placed with pinned seeds, chosen by
  scanning seeds so the guided move ends in a cascade and makes no special before its time.

| L | id | Guided move | What it shows | Goal | Moves | SLOPPY path bot (40 games) |
|---|---|---|---|---|---|---|
| 1 | first | swipe up (1 step) | a line, then 5 cascades: 6 Ferrite from one swipe | 20 Ferrite | 20 | 40/40, median 7, max 15 |
| 2 | path | up, right, right | two lines from one path, then cascades | 30 Cryo + 30 Ruby | 20 | 40/40, median 7, max 12 |
| 3 | drill | up, right (4 in a row), then a 4-step path onto the Drill from above | the Drill bores up the column, 5 lines cascade | 30 Lumen | 20 | 40/40, median 7, max 11 |

  The bot plays paths like an expert (it weighs ~160 paths a move); people will take more
  moves, so the budgets sit well above its worst game. Play them, then tune.
- 2026-10-19 (power-ups v2, `docs/design/powerups.md`): the Drill is now the Pulsar (twin
  beams), 2x2 squares match. Level 1 got a second rock row (14 rocks; the guided path still
  cracks 4 with 6 lines); seeds re-picked for the new rules: level 1 seed 256 (bot median 4),
  level 2 seed 108 (6 cascades after the Pulsar fires, median 7), level 3 median 7.
