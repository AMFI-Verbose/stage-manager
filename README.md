# Stage Manager

A single-file stage manager's book for backstage work — prop tracking, a half-round virtual
stage with draggable blocking, recorded movement paths that play during the run, typed movement
directions the page animates itself, and a **run board** built to be held in one hand while you
call a show.

Open `StageManager.html` in any modern browser. No build step, no server, no dependencies.

## Run board — what to watch during the show

**Run show** is the backstage screen. Everything you need to answer "who should be out there
right now?" sits in one view:

- **Now on stage** — the live floor for the scene you are in: actors as coloured discs at their
  blocking marks, props as small tags. Under it, a row of name chips — tap one to check that
  actor off as they arrive; the disc gets a green ring. `Clear checks` resets the scene.
- **Paths** — when the scene has recorded movement paths, the floor header shows the count and a
  **Replay movement** button; the actors with paths follow them when the scene begins.
- **Wings** — everyone who is off stage right now, so you know who is waiting.
- **Standby** — the next cue with its type (SQ / LX / PQ / SC), trigger and duration, plus a **THEN**
  list of the two or three cues after it.
- **Now cueing** — the cue you called, with its note.
- **Next scene** — the oncoming scene's floor plan plus explicit **ENTERS / EXITS** lists,
  so you can catch the changeover before it happens.
- **Called** — the last five cues, as a record.
- **GO** — sticky at the bottom of the screen, and each GO walks the floor to the next scene's
  blocking before your eyes (see **Moving people**). `Space` = GO, `Esc` = leave the run.
  The `↓ ↑ ⇄` buttons next to the clock turn the floor round, same as in the plan.
  `◀ Previous scene` / `Next scene ▶` jump to the neighbouring scene that has cues,
  `↩ Back one cue` steps back a single cue.

Running clock counts from when you entered the run. At the end of the cue list the board flips
to **END OF SHOW** with the total called time.

### Using it on a phone

Open the file in a mobile browser, add it to the home screen, and turn the phone sideways.
Below 720 px the sidebar becomes a scrollable strip along the top and the GO button grows — the
run board is the only view worth using on a small screen.

## What's inside

**Overview** — the run order act by act, with cast calls, per-scene timings and flags for
missing props or unassigned cues.

**Scenes & stage** — a plan view of a half-round floor: flat back wall upstage, arc into the
audience. Actors are coloured discs, props are tags preset along the back wall. Drag either
one and the position saves to that scene. **+ act** sits outside the scene tabs, at the right edge of
the tab strip, and adds another act. Click an act label in the tabs (or the act heading on
Overview) to rename it.

The **HOUSE** buttons turn the whole floor round without touching a single blocking mark:
`↓` puts the audience at the bottom of the screen, `↑` at the top, `⇄` mirrors stage left and
right. Use them when you are standing on the opposite side of the room, working from the
audience's point of view, or reading a plan drawn the other way up. The setting is remembered,
and it applies to the run board too.

**Cast & doubling** — enter/exit counts per character, doubling notes per track.

**Props** — quantity, status (Ready / In use / Needs work / Missing / Struck), location, and the
scenes that call them.

**Cue library** — all SFX, LFX, prop and LED screen cues, with triggers and durations. Screen
cues carry a group tag: **Main** backdrop, **Side** L/R screens, or **Portable** onstage panel.

**Cue sheet** — a printable running order; cue numbers are generated per type (SQ / LX / PQ / SC).
The print drops the buttons and the ▸ column, folds each scene label into its first row, and
fits the whole book on two A4 pages (verified with the full 62-cue Snow Queen).

**Settings** — switch the interface between English (the default) and Simplified Chinese. The
choice is saved in this browser; the show, the demo and imported files keep their original text.

## Moving people

The cast moves itself. **Auto-move** is on by default: change scene in the plan, or press **GO**
in the run, and every actor already marked on the floor walks from where they stood to their new
mark — staggered, so you can see the changeover resolve. Anyone who was not in the previous
scene slides in from the wing nearest their mark. Speed is `slow / normal / quick` (2.6 s → 0.85 s).

Turn it off if you only want the marks to snap. `▸ Line up` runs the same animation from the
wings on demand — everyone goes out, then walks on — which is the quickest way to show a
designer what a scene looks like as it assembles.

You can also move people by hand. Drag a token, or click one and nudge it with the arrow keys
(hold Shift for 5% steps). ⌘/Ctrl Z undoes the last move or steps back through the last deletes
(up to 20; cleared when you edit again). Delete sends the selected actor to the wings.

Better still, type the blocking into **Movement directions** and press **Run moves**
(⌘/Ctrl ↵ also works):

```
Snow Queen crosses to downstage left
Gerda and Kay to centre
Kay moves upstage
Gerda enters from stage left
The Snow Queen exits
Everybody to marks
```

Names resolve against roles and actors, doubling included — both `Reindeer` and `Randolph`
reach the same track, and articles are ignored, so `Snow Queen` and `The Snow Queen` both work.
Partial roles work too: `the robber girl` finds *Little Robber Girl*, `the old woman` finds
*Old Woman of the Garden*. Places are `upstage / centre / downstage` × `left / right`, plus
`enter`, `exit` and `to marks`. Lines the app cannot read stay in the log with a hint instead
of guessing. **Undo run** reverts the whole batch at once.

Chinese directions use the same parser: `Gerda 走到左前`, `Kai 退场`, `所有人回位`. Position
words are `前 / 中 / 后` × `左 / 右`, plus `上场`, `退场` and `回位`.

## Movement paths

Select an actor on the Scenes & stage floor, then use **Movement paths**:

1. **Record path** (or **Edit path** if one exists)
2. click points on the floor in the order you want the actor to walk
3. **Save path**

The path starts from the actor's current mark. It is stored per scene and actor (up to 30 points),
travels with Export / Import, and **Clear path** removes it. **Preview path** plays it in the stage
editor. **Copy blocking from…** copies paths too.

In **Run show**, when a scene begins, actors with a path are placed where the book has them on that
cue and follow it; auto-move handles the rest. GO within the same scene does not restart it, and
**Replay movement** plays it again.

Paths and cue blocking share the same floor, so one has to give way. A path is walked on the first
cue of its scene, starting from wherever the book puts that actor on that cue. Its last point is
where the actor stands for the rest of the scene — until a cue line moves them: the written cue
always beats the recording, and from that cue on the floor follows the book. If the scene's own
opening cue already moves the actor, there is nothing to walk and the path is skipped.

## Blocking written into the book

A scene is not one frozen picture. Every cue can carry its own blocking line, in the same
language as above, and the floor moves as the cues go:

```
LX01  Grandmother to centre; Gerda and Kai to downstage centre
SQ04  Kai crosses to downstage right; Gerda to downstage left
SQ05  the Snow Queen enters from stage right; Kai to centre
```

You write these in the run: the **Now cueing** card has a *Blocking on this cue* field, and
anything you type takes effect the next time the floor redraws. The stage page lists each
cue's beat under the cue text, so the plan reads as a sequence rather than a snapshot.

Two rules make it trustworthy backstage:

- **Replay, not drift.** The floor for cue *n* is rebuilt from the scene's author marks plus
  every blocking line up to that cue. Go forward, go back, jump a scene — the same cue always
  gives the same floor. Nothing accumulates, nothing needs saving.
- **People can come and go mid-scene.** `enters` puts a body on the floor who was never in the
  scene's cast list, `exits` takes one away, and `everybody to marks` resets the scene. The
  wings list and the on-stage count follow along.

**▶ Play the book** runs the whole show itself, using each cue's own duration as the beat
(`loop` counts as 9 s, `—` as 7 s). Leave it on rehearsal speed and watch blocking resolve
without touching anything; it pauses on end of show, on leaving the run, and on jumping scenes.
Space still means GO, so you can drive it by hand whenever you like.

Crossing cues animate: the floor remembers where it stood at the previous cue and walks
everyone from there, so a cue that moves three people looks like a move rather than a cut.

## Buy list & wardrobe

Page 07 carries the production's own paperwork, typed in from the two sheets:

- **Props to buy** — 27 lines in the order they appear on the buy list. Tap a line when the
  thing is actually in the building; the header keeps the running total.
- **Gap check** — reads the plan against the paperwork and says where they disagree: which
  buy-list items share a word with a tracked prop, which tracked props nobody listed, which
  wardrobe characters have no cast track, and which tracks the costume sheet has nothing for.
- **Wardrobe** — 19 characters with performer, outfit, hair and jewellery, straight from the
  costume sheet. Entries that also exist as a cast track are marked *in the plan*.

- **Company** — the script's own cast page: 23 parts with the gender the script gives
  them (8 female, 7 male, 7 marked * for either), the performer where the paperwork names
  one, and a note of which parts already sit on a cast track. Parts with no name yet read
  *no name yet* rather than guessing. Where this production departs from the printed
  script — Blue Northern is played by Ellen on stage, not as the script's V.O. — the part
  carries an **on stage** tag and a note, so the difference is recorded rather than silently
  "corrected".

Character spellings follow the costume sheet and the script: the boy is **Kai**, not Kay. Older saves are
renamed on load, so nothing you typed is lost.

Everything here saves with the show and rides along in **Export**, so the buy list and the
blocking live in one file.

## The seeded show

The Snow Queen (Ruth Cantrell 1983 adaptation) — 2 acts, 9 scenes, 23 tracks, 31 props, 62 cues
(18 sound, 10 light, 10 prop, 24 screen). Every block above can be edited in the app; the seed
is just the starting book.

## Data

Everything lives in your browser's localStorage under `stagecraft.v2` — nothing leaves the
machine. **Export / Import** move a production as JSON, paths included; **Reset** rebuilds the demo.
Clearing site data wipes the show, so export before you do.

## Files

```
StageManager.html   the whole app — inline CSS, inline JS, no external requests
README.md
.gitattributes      keeps line endings LF so the file opens the same everywhere
```

## Working on it — GitHub Desktop

The repo is `https://github.com/AMFI-Verbose/stage-manager` and `main` tracks `origin/main`.

1. **File → Add local repository…** → choose the folder that holds `StageManager.html`
   (`~/Doubao/chats/2026-11-25/new-chat`). GitHub Desktop will find the existing `.git`
   and list it in the sidebar.
2. Edit `StageManager.html`, and the change appears in **Changes** on the left.
   Write a summary in the bottom-left box, press **Commit to main**.
3. Press **Push origin** (top bar) to publish. **Fetch origin** pulls anything new.
4. **Repository → Repository settings…** is where you would add a remote or change the default
   branch, if you ever need to.

Because the app is one file, a diff shows the whole `<style>` or `<script>` block changing at
once — commit a working version each time, and use **History** to roll back if a change breaks
the show.
