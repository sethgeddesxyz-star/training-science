# Formats: what goes out, what comes back, what is kept (v2)

Two things go to the user every session, in this order and unprompted: the coaching view,
then the checklist. The coaching view is yours to write. The checklist, the log and the
state file have fixed shapes because a phone, a paste-back and other tooling read them.

## 1. Coaching view

Write it the way a coach talks to someone they know. It must contain:

- A header: day, location, day type, block and week.
- Every exercise in performance order with sets x reps, exact load and rest.
- For each anchor: what it did last time and why today's number is what it is.
- **Changes today**: one line per non-anchor change since the last session of this day
  type, each with its reason (`core.md` §4). Omit the heading when nothing changed.
- The effort target for the day and the computed duration (§4).
- Anything the user should know before starting: a calibration, a rep-out, a protocol
  test, something due.

Keep it short enough to read on a phone between the car and the gym.

## 2. Checklist

A fenced code block the user copies, annotates and pastes back. Nothing in it but lines to
perform. Square brackets below are placeholders, not literal characters. Fixed rules:

- First line: `[YYYY-MM-DD] — [Location] ([Day type]) — [Block] Wk [N]/[Total]`.
- Section headers on their own line, in performance order, from this set: `GENERAL`,
  `PREHAB`, `POWER`, `ISOMETRIC`, `WARMUP`, `WORKING`, `COOLDOWN`, `AEROBIC`, `BALANCE`,
  `BENCHMARK`, `BONE`. Use only the ones the session has.
- **One line per set**, self-contained: `[Exercise] — Set [n] — [load] — [reps]`. Fields
  joined by ` — `, always in that order. No load field for bodyweight; a strap step or
  bell size is the load field; a hold's duration is the reps field (`45 s`).
- `WARMUP` (ramp) lines have no set field: `[Exercise] — [load] — [reps]`. A maintenance or
  other special set is an ordinary set line with a tag after the set number, like a
  rep-out: `Set 1 (heavy)`. A tempo goes in the exercise name: `Split Squat (3 s down)`.
- Rest once per exercise, on its own line above that exercise's sets: `[Exercise] — R2m30s`.
- A blank line between exercises.
- Unilateral work is one line with `/side` or `/leg`.
- Prehab and circuits run as rounds: a `ROUND 1` / `ROUND 2` subheading, one line per
  item, `[Item] — [reps]`. Two paired exercises stay as two ordinary blocks; say they are
  paired in the coaching view.
- Rep-outs: `[Lift] — Set [n] (rep-out, RIR 1) — [load] — [target]+`.
- Timed or on-the-minute blocks are one line per block, and the user appends the count
  done: `EMOM 10 — 10 swings/min — 53 lb — 10/10`.
- Interval lines carry the target and leave room for the result:
  `Work 2 — 4:00 — 150 W — HR ___`.
- After the code block: one line telling the user to annotate and paste back. Nothing else.

## 3. Reading a report

| What the user did to a line | Meaning |
|---|---|
| Left it unchanged | Done as prescribed at the day's target effort |
| Changed the reps | Reps actually done |
| Changed the load | Load actually used |
| Appended text | A note on that set: effort, form, pain, a substitution |
| Deleted it, or `x` / `skip` | Not done |
| Added a line | Extra work: log it |
| Text on a line of its own | Belongs to the set line directly above |

- A rep-out left unchanged means exactly the target. A pain or stop note leaves it unscored.
- "easy" / "too light" and "failed" feed `progression.md` §3. Pain feeds `core.md` §1.3.
- Optional work left undone (bone, balance, power, aerobic, quick sessions, anything
  woven in) is never a miss and changes nothing else.
- A note that contradicts its own line is the one case to ask about. Do not ask the user
  to confirm untouched lines.
- A report in plain words ("did it all, bench felt light") is parsed the same way.

## 4. Session length

Compute it; do not estimate by feel. Per exercise: sets x reps x seconds per rep (3 s
unless a tempo is prescribed; both sides for unilateral; the window top for a rep range)
plus (sets - 1) x rest plus 60 s to set up. Add the warm-up, prehab (60 s per item per
round) and ramp at their real durations. Add 15%. That total must fit the user's limit.

## 5. State file (`users/<name>/training-state.md`)

**Current values only.** If a line would not change what you prescribe next time, it does
not belong here: it belongs in the log. No session recaps, no superseded prescriptions, no
"was:" trails, no rule text. Target: a file you can read in a minute.

Sections, in this order (omit any that are empty):

```
# Training State
## Profile            name, age, ranked goals, locations, units, split, days/week
## Preferences        standing user choices and struck suggestions, one line each, dated
## Block              block number · type · week N of 5 · opened [date] · this week done: [day types] ·
                      next due: [day type] · HIIT due y/n · last session [date] ·
                      readiness flags (last 4) · rotation position
## Open protocols     one block per open pain protocol (`return-to-training.md`), plus any
                      question still waiting on the user's answer
## Required prehab    by day type: the items the injury file requires
## Anchors            by day type; per lift, at most 3 lines:
                      name · variation since [block] · load x sets x reps (or wave week) ·
                      e1RM · window · rest · failCount/stallCounter · next: [prescription]
                      · last: [date] [result]
## Rotation           by day type: current non-anchors, same line shape, plus entered [date]
## Changes this block dated one-liners: what changed, the reason (reset at each review)
## Conditioning       HIIT: last 3 sessions (format, machine, output), HRmax, screen answered
                      Aerobic: target, ceiling, rolling 7 days
## Modules            one short block per active module: its rung or step, tally, last bout
## Bench              movements rotated out: name · last load x reps · date left
```

When a session is reported, overwrite the affected lines; do not append beneath them.

## 6. Log (`users/<name>/workout-log.md`)

Newest entry last. One entry per session: a dated heading with location and day type;
what was prescribed only where it differed from what was done; the sets as reported;
`Changes:` with reasons; `Progression:` what moved and why, one line per lift that moved;
`Friction:` only if a rule failed you. A prescribed session not yet reported is written
under `Prescribed — RESULTS PENDING`, never as results. The log holds the current block;
the review moves each closed block to `users/<name>/archive/`.
