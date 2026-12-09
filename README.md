# Stage Manager

A single-file stage manager's book for backstage work — prop tracking, a half-round virtual
stage that **plays a whole scene by itself**, and a **run board** built to be held in one hand
while you call a show.

Open `StageManager.html` in any modern browser. No build step, no server, no dependencies.

## Run board — what to watch during the show

**Run show** is the backstage screen. Everything you need to answer "who should be out there
right now?" sits in one view:

- **Now on stage** — the live floor for the scene you are in. Discs carry a **role code**
  (`GER`, `SQ`, `S1`, `KAI`), not the actor's initials, so you read the character at a glance;
  the colour matches the name chip below. Props show as small squares until you press **Props**.
  Under the floor, a row of name chips — tap one to check that actor off as they arrive; the disc
  gets a green ring. `Clear checks` resets the scene.
- **NEXT·MOVE** — directly under the floor: dashed rings show where the people who move next
  will stand, and one line names them. The app looks past cues that change nothing and tells you
  how many cues ahead the next move is (`NEXT·MOVE ·3 cues`), so you can see feet about to move
  before you call it.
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
one and the position saves to that scene.

The **HOUSE** buttons turn the whole floor round without touching a single blocking mark:
`↓` puts the audience at the bottom of the screen, `↑` at the top, `⇄` mirrors stage left and
right. Use them when you are standing on the opposite side of the room, working from the
audience's point of view, or reading a plan drawn the other way up. The setting is remembered,
and it applies to the run board too.

**Cast & doubling** — enter/exit counts per character, doubling notes per track.

**Props** — quantity, status (Ready / In use / Needs work / Missing / Struck), location, and the
scenes that call them.

**Cue library** — all SFX, LFX, prop and LED screen cues, with triggers and durations. Screen
cues carry a group tag (**Main** backdrop, **Side L**, or **Side R**) and a slide ID such as
`S8-M2`; the cue description states what the projection shows.

**Cue sheet** — a printable running order; cue numbers are generated per type (SQ / LX / PQ / SC).

## Moving people

The cast moves itself. **Auto-move** is on by default: change scene in the plan, or press **GO**
in the run, and every actor already marked on the floor walks from where they stood to their new
mark — staggered, so you can see the changeover resolve. Anyone who was not in the previous
scene slides in from the wing nearest their mark. Speed is `slow / normal / quick` (2.6 s → 0.85 s).

Turn it off if you only want the marks to snap. `▸ Line up` runs the same animation from the
wings on demand — everyone goes out, then walks on — which is the quickest way to show a
designer what a scene looks like as it assembles.

You can also move people by hand. Drag a token, or click one and nudge it with the arrow keys
(hold Shift for 5% steps). ⌘/Ctrl Z undoes the last move, Delete sends the selected actor to
the wings.

Better still, use the **Blocking pad** in the scene sidebar — built so you never spell a name:

1. Tap the people. Chips come from your cast, filled with the role they play, so `Horace` and
   `Servant #1` are separate buttons and nothing is inferred from what you type.
2. Tap a place on the 3×3 pad — `US L / US C / US R`, `CS …`, `DS …`. **These are stage
   directions**: `DS L` is the actor's left, which is the right of the screen when the audience
   is at the bottom. Say `house left` if you ever mean the audience's left instead.
3. Tap **Move here**, **Enter here**, **Exit**, or **To marks**. A dashed line above the buttons
   shows the exact sentence that will be sent, so there is no hidden interpretation.

**Write line** puts that sentence straight into the chosen cue (`write to cue…`), so a move you
rehearse becomes part of the book and replays on the GO. Two people sent to the same place are
spread along it instead of stacking.

Typing still works in cue blocking lines, and it is now **strict**: a line moves only the people
it names, or nobody at all. `Servant 1 to DS left` moves Servant #1 and leaves Horace — Servant #3
— alone; a role shared by two cast members (`servant` without a number) is refused with the
candidates named rather than guessed. **Undo run** reverts the whole batch at once.

## Blocking written into the book

A scene is not one frozen picture. Every cue can carry its own blocking line, in the same
language as above, and the floor moves as the cues go:

```
q3   Kay crosses to downstage right; the Troll exits upstage right
q5   the Snow Queen enters from stage right; the Snow Queen to upstage centre
q9   Kay exits; the Snow Queen exits
```

You write these while prepping, not while calling. The run shows the cue's blocking as
read-only text, and the field sits folded under **edit blocking · prep only**. The blocking pad
on the stage page writes them for you. The stage page lists each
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

## The blocking comes from the script

The book is built from the licensed script (Ruth Cantrell's adaptation, the YouthPLAYS copy
issued to Hiba Academy Shanghai) rather than from typed-in guesses. Every bracketed stage
direction in the nine scenes became a **beat** — 115 of them — and the run board walks beats.

| Scene | Beats | Scene | Beats |
|---|---|---|---|
| I.1 Cottage, Court & Cave | 24 | II.1 Forest Twilight | 15 |
| I.2 The Snowy Hill | 15 | II.2 The Northern Tundra | 7 |
| I.3 The Conjure Woman Garden | 12 | II.3 The Ice Palace | 20 |
| I.4 The Frozen Pond, Lapland | 9 | | |
| I.5 The Ice Wastes | 5 | | |
| I.6 Ambush on the Plain | 8 | | |

- **One beat, one sentence of blocking.** `B4 Cave — the Goblin brews` moves the Goblin to
  downstage right; the note under it carries the light and the cauldron. The run board shows
  the sentence, the note, the floor, and the next thing that moves.
- **A scene opens on its first beat.** The tableau is that beat applied to an empty stage, so
  the cottage family is in the cottage before the court lights — they are not left standing
  over from the previous scene.
- **The floor for B*n* is rebuilt** from that tableau plus every beat up to it. GO, back one,
  jump scene: the same beat always gives the same picture, and nothing accumulates.
- **Design cues stay paperwork.** The 68 sound / light / prop / screen cues live on pages 05
  and 06 with their standby and duration; their blocking lines were removed, so no cue drives
  the floor twice. Total book: 183 cues.

**People can be on stage and out of the light.** I.1 plays three areas on one set — cottage
downstage, court upstage, cave in the corner — and they are separated by light, not by exits.
The blocking language therefore has two more verbs:

```
dark Grandmother; dark Gerda; dark Kai        the cottage pool goes out, they hold position
lit The Snow Queen; lit Servant #1             the court comes back up
```

Anyone standing dark draws as a **dashed hollow ring** with their code, in grey. They stay in
the on-stage count and they stay out of the wings list, because the SM still needs to know a
body is there for a quick change or a cross in the dark. The header reads
`3 lit · 6 standing dark · 14 in the wings`, and each name chip carries a `dark` tag.

I.1 runs three areas on one set, and the light does the separating — the app follows it:

- Gerda, Grandmother and Kai sit in an **orange fireplace pool** that stays up from the top of
  the scene to its end. They never go dark, and they are never "off"; they are in the room.
- When the story starts the light goes onto **the Snow Queen and the servants** — court up in
  warm gold, cottage pool still holding behind them.
- When the Goblin is first mentioned the light goes to the cave and **the eyes are a picture on
  the screen, no body**. The Goblin himself comes on later, **from stage left**, and only then
  is there a person in the cave.
- He is **driven across into the cave by Servants 1 and 2** — taken by the arms out of the court
  and walked to the stage-left corner where the caldron sits. He does not exit; the court dims
  behind them and the servants step back into the dark.
- **The Goblin and the Handsome Servant are one actor** (confirmed doubling): he drinks the
  mixture, the cave goes out, he crosses in the blackout to the **stage-right wing**, and the
  Handsome Servant walks on from stage right. The legs in the caldron are a prop gag — they are
  never the actor, so the change is never rushed.

Where the script says something vague — "they cross", "the others go" — the beat uses one
default: the person the line is about goes downstage centre, the group arcs upstage. That is
an approximation on purpose, and it is the thing to correct in prep with the blocking pad,
never during the show.

## A scene that plays itself

**Scenes & stage** is no longer a board you arrange by hand. Pick a scene, press **▶ Start the
scene**, and it performs: everyone walks their own beats in order, entrances come in from the
wing they actually use, exits leave through theirs, and the lights hand over from the fireplace
pool to the court to the cave as the script says they do.

The whole of I.1 runs in **1:27**. Timings are not guessed — each beat is timed from how far
people have to walk on that beat, so a small sidestep is quick and a cross from the cave to the
court gets the time it needs.

Three controls, no typing:

- **Space** — play / pause.
- **← →** — back and forward exactly one beat. This is the whole show in two keys: step through
  the scene and watch who moves, who is lit, who is standing dark.
- **The bar** — click anywhere to jump to that moment. Every beat is ticked on it.

If the scene has a lead-in, the clock starts there and the floor holds still until the first
line — press **→** once and you are past it.

Then **Plan** if you want to take over by hand; that hides the player and gives you the draggable
plan back.

### What the floor is telling you

| you see | it means |
| --- | --- |
| solid disc, coloured | on stage and **lit** |
| dashed disc, faded | on stage, **standing in the dark** — a body to account for, not to cue |
| big letters | the **role code** — GER, SQ, GOB, S1 |
| small tag above | the **performer** — SS for Sarah Shan, MZ for Matthew Zhuang |
| disc sliding in from an edge | an **entrance from that wing** — stage left is the right of the screen |
| disc sliding off an edge | an **exit to that wing** |
| ring around the disc | lit and currently the beat's subject |

Nobody is ever stacked on top of anybody: overlapping discs get pushed apart a few percent so
you can always count heads. The position on the floor is the true mark; only the drawing is
nudged.

### Why it is timed this way

A stage manager watching a scene does not read a list — they watch a shape and notice when it is
wrong. So the player shows the *shape* of the scene over time: who is where at 0:24, what the
floor looks like when the court goes dark, how long the Goblin is actually in the cave before he
comes back as the Handsome Servant. You can run it at 0.6× to study a handover, or 2.4× to get
through a scene you know.

The **Run show** board is unchanged — that is still the cue-by-cue, one-hand, press-GO screen for
calling the performance. The player is for prep and for checking, not for calling.

## What the real paperwork changed

The licensed script (*The Snow Queen*, Ruth Cantrell, YouthPLAYS — issued to Hiba Academy
Shanghai), the props buy list and the costume sheet all disagree with what a stage manager would
assume, so the app now encodes the production rather than the assumption.

**Doubling is checked, not assumed.** The printed script casts twenty-three parts onto twelve
tracks and prints the pairing. Our company does not follow it — Sophia plays Grandmother while
Thea plays Cawtrina, Matthew plays Horace while Cynthia plays Servant #3 — but one person per
name is now the rule, so the **Cast** page can group the parts a single performer carries.

It then asks the only question that matters: are they ever on the floor as both? Harold is
Goblin and Handsome Servant in the same scene, which is *not* a problem — he takes the goblin
mask off and the change is done, so the page marks it "changes inside I.1 — no wing trip
needed". A red warning is reserved for a beat that leaves the same person standing on stage
twice, which no amount of running will fix. The panel reads the blocking, not the opening
tableau, so a part counts as "in" a scene if any beat calls it.

**Some scenes open before anybody speaks.** The garden plot is marked `20 secs lead in (WW)` and
the plain is marked `30 secs music intro`; both scenes now carry a **LEAD-IN (S)** value on the
stage bar, and the player holds on the opening tableau for exactly that long before beat 1.

**The flowers do not walk on.** The garden plot says `Flowers: 4 preset on stage` — so Tiger
Lily, Dandelion, Daffodil and Weeping Willow are planted on their marks and stand there dark, and
each one is *lit* on the panpipe trill instead of entering. At the end of the scene they go back
into the dark where they were; nobody crosses off.

**Props grew three lines** the buy list had and the app did not: two fake candles, two hats, two
capes. And four things the plots mark but the inventory missed: the gypsies' **banner** (forest),
two **ice pillars** and the hand **prism** (palace), and the second **candle** that dies when the
Queen appears at the cottage window.

**Cast corrections:** Servant #2 is Maisie (she holds the scroll, then works the mirror swap),
Servant #3 is Cynthia with the baby, Horace is his own track, and Weeping Willow is Maisie — the
old "Maria" in the cast page was wrong.

**The floor is drawn the way the plot is drawn.** The sketches are performer's-perspective: the
`L` wing is on the left of the page and the LED wall sits along the bottom edge, which means the
house is at the top. The stage diagram now opens that way — *Mirrored · audience top* under the
HOUSE toggle — and the blocking pad is laid out to match, so tapping `DS L` puts a person where
`DS L` is on your drawing. The two small buttons next to HOUSE flip either axis back to a
house-view plan if you ever want to read it that way.

**Three areas, not three scenes.** I.1 is one set divided by light and never struck: the cottage
takes the whole front of the stage, the Queen's palace sits back-left, the Goblin's cave sits at
the stage-right corner. Nobody walks a wall on. The Goblin enters from stage L, tugs the Queen's
sleeve at the palace edge, and is walked the width of the stage into the cave by S1 and S2 — who
turn round and are back inside the palace on the very next beat. The Queen never leaves her
corner; she recoils where she stands and the palace goes dark around her. The cottage is the
smallest footprint of the three: chair, candle, two children at her knees, one pool. The eyes are an image on
the back LED wall, not a separate panel, so the prop list no longer carries a "cave eyes panel".

**Downstage means the apron.** `downstage` used to resolve to a mark only a third of the way
down the half-disc, which is why anyone put "at the front" still looked mid-stage. The row words
now go apron (86) → downstage (76) → centre (50) → upstage (24) → back (24), so the cottage sits
on the front edge of the curve and the palace can be a proper block with depth in it: the Queen
stands at the front of that block and her servants are ranked behind her, never in front.

**Three beats were missing from the end of I.1.** The script has Horace leave with the baby, the
servants come back in silver and blue with the medallion, and the Queen send them north to find a
more suitable climate. All three now run before the cottage comes back up: *Horace takes the
baby*, *Silver and blue — the medallion* (Ellen, who then plays Blue Norther), *The order north*.

## Buy list &amp; wardrobe

Page 07 carries the production's own paperwork, typed in from the two sheets:

- **Props to buy** — 26 lines in the order they appear on the buy list. Tap a line when the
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
  script — Blue Norther is played by Ellen on stage, not as the script's V.O. — the part
  carries an **on stage** tag and a note, so the difference is recorded rather than silently
  "corrected".

Character spellings follow the costume sheet and the script: the boy is **Kai**, not Kay. Older saves are
renamed on load, so nothing you typed is lost.

Everything here saves with the show and rides along in **Export**, so the buy list and the
blocking live in one file.

## The seeded show

The Snow Queen (Ruth Cantrell 1983 adaptation) — 2 acts, 9 scenes, 23 tracks, 28 props,
68 design cues (18 sound, 10 light, 12 prop, 28 screen) and 115 blocking beats. Retained scenery
includes the tree panels, snow mounds and snowball pile, garden gate and flower pots, and the
cave workbench; the only pieces not built are the mantel candles, palace ice pillars and cottage
window panel (their locations read through projection and light). The kept props are
action hand props plus the key furniture. The II.2 tundra
scene uses one continuous panorama (S8-P1) split across Main, Side L and Side R rather than
separate side images. Each scene's **Projection & set design** card lists the
Main backdrop PPT, side-screen content, lighting, sound and set dressing. Every
block above can be edited in the app; the seed is just the starting book.

## Data

Everything lives in your browser's localStorage under `stagecraft.v2` — nothing leaves the
machine. **Export / Import** move a production as JSON; **Reset** rebuilds the demo.
Clearing site data wipes the show, so export before you do.

## Files

```
StageManager.html   the whole app — inline CSS, inline JS, no external requests
README.md
.gitattributes      keeps line endings LF so the file opens the same everywhere
```

## I.2, taken from the script line by line

The hill was the second scene rebuilt against the printed text, and it went from fifteen beats
to thirty. What the old version had skipped: the white flag that Jan holds up as John's trick,
the race up the hill and the four lines of cruelty afterwards, the empty stage under the wind
between Kai leaving and coming back, and the whole last movement — the bells, the sleigh, the
snow cover, the wave Gerda returns, and the conversation about Blue Norther, Frostbite and the
Snow Drifts that sends her north.

Two of the production's own choices are now fixed in the data, because the plan and the script
disagree with what the app had guessed:

- **The crystal sleigh comes on and goes off stage left**, with the jingling bells following it.
  The red sled waits downstage right where Kai takes it, and it goes off with him.
- **Everyone leaves stage left.** Gerda, Jan and John run that way for the hill; Kai follows
  them; he comes back the same way with the muffler, drops it on the deck near the sled, and
  Gerda picks it up as the sleigh pulls away.

The muffler is a prop again rather than a line of description, the white handkerchief is on the
prop table, and the sled is a real record because it comes back with Kai in the ice palace.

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
