# Spike findings — Chord 3.6.0, Sharpee 5.3.0 (2026-09-10)

Run against a throwaway 2x2 cave before the real map was written. Each form was
gate-checked with `sharpee compose --check` and then played with `sharpee play`.

| Form | Verdict |
|---|---|
| `select randomly` with `move` statements in `before the game starts` | Works. Placement varies per run; `sharpee play` picks a fresh seed each time. |
| `phrase detail while the wumpus is in X or the wumpus is in Y:` on a room | Works. Two details on one room both fire and append in declaration order. |
| `on every turn while the wumpus is here` / `kill the player` in the header | Works, and collapses what would have been an `after the player entering` clause in all 16 rooms into two header lines. The room description renders first, then the death. |
| `move the wumpus to a random adjacent room` | Works. Adjacency as a *move destination* ships even though adjacency as a *condition* is an explicit ADR non-goal. |
| `define condition` referencing another `define condition` | Works. Conditions compose. |
| `concealed` on the wumpus | Needed. Without it the room prints "You can see wumpus here." one line before the death. |

## The one that bit

**`win` does not halt the statements after it.** A `win` that fires still lets the
rest of the action body run, so a naive fallthrough prints the miss text *after*
the ending:

```
> shoot east
The arrow goes into the dark and something very large stops breathing.

*** You have killed the wumpus ***

The arrow clatters off bare rock. Somewhere, something wakes up.
```

Every statement after a conditional `win` needs its own guard. The shape adopted
here sets a state on the hit, then keys both the `win` and the miss branch off
that state, so the lookup table stays flat and no condition is written twice:

```chord
  change the wumpus to shot when the player is in the Cave Mouth and the wumpus is in the Font
  ...
  win kill-wumpus when the wumpus is shot
  phrase arrow-missed when not the wumpus is shot
  move the wumpus to a random adjacent room when not the wumpus is shot
```

## Ordering trick for a one-way state ladder

Advancing a `states: sleeping, stirring, hunting` ladder by one step per miss has
to be written **backwards**, or a sleeping wumpus advances twice in one turn as
the statements run in order:

```chord
  change the wumpus to hunting when the wumpus is stirring and not the wumpus is shot
  change the wumpus to stirring when the wumpus is sleeping and not the wumpus is shot
```

## Toolchain

`@sharpee/*` 5.3.1 is broken for npm consumers (`ERR_PACKAGE_PATH_NOT_EXPORTED`
on `./assertion-core`, which kills `sharpee test`). Pinning the nine direct
dependencies to 5.3.0 is **not** enough — 25 transitive `@sharpee/*` packages
still resolve to 5.3.1. This project pins the whole scope with an npm
`overrides` block.

**Resolved 2026-09-12.** 5.4.1 publishes its subpath exports again, and the
temporary shim this project carried for it is gone. The `overrides` block stays,
as deliberate whole-scope pinning.

---

# Second pass — the irregular cave (2026-09-11)

Found while rebuilding the game as 25 rooms on a cut lattice.

| Form | Verdict |
|---|---|
| Diagonal exits (`northeast to the Sump`) | Work. The direction set is eight compass points plus up and down, so a lattice can carry corner-wise shafts. |
| `prologue:` in the story header | Exists, and takes multi-line prose with blank-line paragraph breaks. The terminal client does not print it; the browser client does. |
| `phrase detail` with no `while` | Refused — `analysis.detail-unconditional`: *"unconditional detail belongs in the description."* |
| Multi-word entity heads in tests `states` | Never match. `wumpus.location = Drum` passes; `slime pit.location = Cistern` fails silently because the head is two words. At 5.4.1 the failure is loud (*Could not parse expression*) and a one-word alias works as the head; see the workspace's `reference/tests-document.md`. |

## `move the player` is a silent no-op in the start block

This one cost the most. `before the game starts` accepts

```chord
  move the player to the Shambles
```

gate-clean, and then **does nothing** — the character stays wherever `starts in`
put them. The first sign of it was the player waking up inside the slime pit and
dying on turn one, because the hazards had moved and the player had not.

Naming the character entity works:

```chord
before the game starts
  change the player to the hunter
  select randomly
    move the wumpus to the Drum
    move the slime pit to the Cistern
    move the hunter to the Shambles
  ...
```

`the player` presumably is not bound yet at that point in the boot. Nothing
warns; the story simply starts in the wrong room.

**Changed at 5.4.1.** The same line now stops the story loading — `Error loading
story: No player entity exists yet.` — which settles the guess above: `the player`
is not bound until the start block has run. It is still gate-clean. (2026-09-16)

## A `detail` cannot carry a line break

`phrase detail while …:` appends inside the description's paragraph, and it
**silently drops `{br}`** — at the start of the text, in the middle, anywhere.
So a detail can never be given a line of its own.

That matters for anything the player needs to find at a glance. The tunnel list
here ("Tunnels lead north and east.") began as a detail and rendered as the tail
of a five-sentence paragraph. It became a header daemon instead (at 0.4.0 the daemon moved onto the
`cavern` trait - see the fourth pass):

```chord
  on every turn
    phrase tunnels-cistern when the player is in the Cistern
    phrase tunnels-font when the player is in the Font
    ...
  end on
```

A bare `on every turn` with no `while` is legal. Daemon output is its own block,
so the tunnel list lands under the room description with a blank line above it,
which is what the original did with TUNNELS LEAD TO. It also correctly prints
nothing on a turn the player dies, because the kill ends the turn first.

---

# Third pass — the tutorial and the recall command (2026-09-11)

## A story state cannot name an absence

`states: unblooded, blooded` is refused — `analysis.negated-state`: *"`unblooded`
names the absence of `blooded`, not a condition of the story."* The latch for
"has the player seen blood yet" is `states: searching, warned` instead. Both
names say what the story *is*.

## Asking about the room the player is standing in

MAP reports how well the player knows the room they are in. The obvious shape is
one line per room per rung — 75 of them. The short way is an **open condition**:
one that mentions `it` is a predicate over entities, and `any <condition>` asks
whether anything satisfies it.

```chord
define condition here-new: it is seen-once and the player is in it
define condition here-again: it is seen-twice and the player is in it
define condition here-known: it is well-known and the player is in it

define action recalling
  grammar
    map
    remember
  phrase recall-new when any here-new
  phrase recall-again when any here-again
  phrase recall-known when any here-known
```

`the player is in it` is legal, and `any` finds the single room that is both at
that rung and holding the player. Three lines instead of seventy-five.

The rungs themselves are an ordinary one-way ladder stepped on the way in,
written backwards so a room cannot climb two rungs in one turn:

```chord
  after the player entering
    change the Larder to well-known when the Larder is seen-twice
    change the Larder to seen-twice when the Larder is seen-once
    change the Larder to seen-once when the Larder is strange
  end after
```

**`after the player entering` does not fire for the room the player starts in.**
Being placed there is not entering it, so the starting room stays on rung zero
and reports itself as never visited while the player is standing in it. The
start block seeds it: each arm of the `select randomly` ends with
`change <that room> to seen-once`.

## The auto-map that was built and then removed

**Superseded at Chord 4.0.0.** Code hatches are gone from the language (upstream
ADR-361): `define text … from` no longer parses, so the route below is closed,
not merely unused. The notes stay as history.

An earlier pass drew a real ASCII map from live world state, as an ADR-259 text
hatch (`define text mapgrid from "./map.ts"`). It worked, and it is gone — the
design went somewhere better, and the findings are kept because the next person
to want computed text will hit all of them:

- **`sharpee build` handles a hatch-bearing story.** `hasHatches` selects a build
  route rather than failing it; the build generates `src/hatch-modules.ts`, checks
  the bindings resolve, and prints a notice that the bundle now carries author code.
- **A text producer can read the world.** Entities are enumerable by walking the
  id space, which is **base 36** with a kind prefix: `r01`..`r0p` for 25 rooms,
  `a02` the wumpus, `o01` the slime pit. `r10` does not exist, so a decimal probe
  stops at `r09` and looks like a dead end. `entity.traits.room` carries `visited`
  and `exits` (`{EAST: {destination: 'r02'}}`), and `world.getContainingRoom(id)`
  locates anything.
- **The prose pipeline collapses all whitespace**, which flattens any ASCII art.
  The exemption is on the phrase: `{ kind: 'literal', whitespace: 'verbatim', … }`.
- **That fixes the content, not the rendering.** The spaces reach the DOM and the
  browser collapses them again, so `white-space: pre-wrap` is still needed in the
  author stylesheet. A stale cached stylesheet looks exactly like a rule that does
  not work: the served file was correct while the loaded sheet had zero rules.
- **The font is built in, the bracket spelling is not.** `decorations.css` ships
  an ADR-174 vocabulary — `sharpee-font-mono`, `sharpee-code`, `sharpee-command` —
  all styled monospace. Writing `[font-mono:…]` in Chord phrase text does **not**
  reach it at 3.6.0: it renders literally in both the terminal and the browser.
  Attaching it structurally from a hatch does work, and produces a real
  `<span class="sharpee-font-mono">`:

  ```ts
  return {
    kind: 'literal',
    whitespace: 'verbatim',
    decorations: [{ className: 'sharpee-font-mono', content: [grid] }],
    text: grid,
  };
  ```

  So: font from the platform, whitespace from one line of author CSS.

---

# Fourth pass — Chord 4.0.0, Sharpee 5.5.0 (2026-10-28)

The port to the new language, and the refactor it made possible. Every form
below was gate-checked and played, and the compiled map was diffed against the
0.3.2 build's: the exits are identical, room for room.

| Form | Verdict |
|---|---|
| A `create` block with no kind noun | Refused — `analysis.missing-kind-noun`. The slime pit, the bow and the note each needed `a thing`. The only change 4.0 forced. |
| `create the Cistern, a room, cavern` | Worked on Chord 4.0 to 4.1 (ADR-362). Refused from Chord 4.3.0 (Sharpee 5.8.0, ADR-410: `parse.removed-folded-kind`). The `create` line now holds the name and its `aka` words, and the kind goes on the next line: `create the Cistern aka cistern` / `  a room, cavern` (#4). |
| A region `exits` table (ADR-360 D3) | Works, and is now the whole map. Rows are `the Room: east to the X, south to the Y`; reverses are inferred exactly as for room exit lines. A room joins with `in the Cave`. |
| `on every turn while the player is in it` on a trait, with a per-room `phrase tunnels:` override | Works. One daemon on the trait prints each room's own tunnel list, replacing 25 `when the player is in …` lines. The trait needs a story-level default `tunnels:` phrase or it is `analysis.missing-phrase`. |
| `after the player entering` on a **trait** | Compiles and **never fires**. The same clause on a room block binds to arrival; on a trait it routes as the `entering` action's interceptor (entering a thing), so a room composing the trait is never notified. Nothing warns. |
| `after going` on the hunter, with `each <open condition>` | Works, and is what replaced the 25 per-room ladders. `each here-again` / `here-new` / `here-strange` find the one room that is at that rung and holds the player, stepped top-down so a room climbs one rung per visit. A top-level `when the hunter moves` is `parse.removed-when`; the clause has to live on the actor. |
| `shoot or fire [arrow] north or n` | Works — `or` alternation and `[optional]` words (ADR-267) fold four grammar lines into one and add the short directions for free. |
| A `claims` fragment named by the test manifest (ADR-365) | Works. `sharpee test` walks the declared rooms and verbs and reports *held*: the wumpus can be killed at seed 42 without either hazard room in the set. Claims never fail the build, by design. A `never` claim about a room outside its own set is held vacuously - write the room into the set or do not write the claim. |

## The test document became a test tree

`wumpus-sharpee.tests.json` is not read any more. `sharpee test` wants a
`wumpus-sharpee.tests/` directory (ADR-355): a `manifest.json` and one file per
segment of the branch tree, every card carrying an id. The old document was
converted card for card. Two things changed in the conversion:

- **A card that ends the story ends its line.** It carries `"ending": "<id>"`
  (`eaten`, `swallowed`, `woke-it`, `kill-wumpus`) and nothing may follow it. The
  engine now refuses a turn after an ending outright, so the old `look` /
  `restart` / `look` check after the kill cannot be written as a tree line any
  more. RESTART after an ending was checked in the browser instead: File →
  Restart gives a fresh layout and a working command line. Typing RESTART does
  not, because the page disables the command line at an ending even though the
  ending prompt says to type it. The shipped 5.4.1 build does the same, so it is
  the platform's, not the upgrade's.
- **The runner derives a test per clause** (ADR-356) and fails the build if one
  fails. Putting the tunnel daemon on the trait first failed it in the two rooms
  holding a hazard at the seed, where the death ends the turn before the list
  prints. The fix is the honest one: the daemon's head says
  `and not the wumpus is here and not the slime pit is here`.

## Adjacency is still authored, so now it is checked

Chord 4 still has no adjacency predicate, so the neighbours are still written
out in the warnings, the first-blood daemon and the arrow flights. What changed
is that `scripts/check-cave.py` now compiles the story, reads the map the
compiler built, and checks every one of those places against it - plus the
four map properties in `docs/cave-map.md`, the start layouts, and every
`SHOOT <direction>` the text tells the player to type. Its first run found the
first-blood tutorial still telling the player to `SHOOT SOUTHWEST`, the bug
0.3.2 fixed only in the note.

## The opening stopped being a turn (2026-11-21)

Sharpee 5.7.0 (ADR-404) runs the opening as a routine outside the turn count.
No `on every turn` clause runs before the first command, so the cavern daemon
no longer printed the start room's tunnels. Nothing else reaches the opening
either: `when the game starts` only orders the three routines (`show-prologue`,
`show-banner`, `do-first-look`) and refuses any other line; the opening's first
look is a real LOOK, but looking consults no clause, and the loader refuses
`after the player looking` on a room or trait ("no standard action consults
`if.action.looking`"); a phrase in `before the game starts` would print above
the prologue; the `the game starts` trigger belongs to chapters only.

What does reach the opening is the room's description, details included. A
`phrase detail while the hunter is waking` carries the list there, and the
daemon wakes the hunter on the first command. Prose renders at the end of the
turn, after the daemon, so the detail is already off by the time any command's
description prints. Two limits shaped it: a detail takes no strategy (no
`, first-time`), and a detail cannot invoke a phrase (`{tunnels}` is refused),
so the list's text is written twice and `scripts/check-cave.py` checks both.

