# Golden session: the v2 acceptance example

One session for the fictional Sam Example (`examples/sample-user/`), then the checks a
reviewer runs on ANY generated session. Opener: "Home, 75 minutes." State: FB-B due,
Hypertrophy week 2 (RIR 2), bench pain protocol in TEST.

## (a) The session

### Coaching view

**Tuesday 2026-10-27 · Home · FB-B · Hypertrophy, week 2 of 5**

Bench is a test after Sunday's pinch: light and slow. Everything else trains normally,
2 reps in reserve.

Warm-up, 5 min: easy stairs 2 min, broomstick hip hinge x 10, arm circles x 10/side,
cat-camel x 8. Prehab, 2 rounds: Band Pull-apart 15, Band External Rotation 12/side.
Ramp sets 45 s apart.

1. **DB Bench Press, TEST**: 3 x 6 @ 35 lb, 3 s down, 1 s pause, rest 150 s. Ramp 15 x 8,
   15 x 5, 20 x 5, 30 x 3. Last: 40 x 10/10/9, pinch on the 45 lb heavy set. One step under
   40 (5 lb is 12.5%, over 10%, so one step), window floor, RIR 3+, no heavy set. Any
   sensation: stop and tell me.
2. **Chest-Supported DB Row**: heavy set 4 @ 40 lb, then 3 x 6-12 @ 35 lb, rest 150 s. Ramp
   15 x 5, 20 x 5, 30 x 3. Last: 35 x 8/7/6, hard. Inside the window: same load, one more
   rep (8/7/7). Heavy set: 82.5% x e1RM 46.7 = 38.5, nearest pair 40.
3. **DB Romanian Deadlift**: heavy set 4 @ 50 lb, then 3 x 6-12 @ 45 lb, rest 150 s. Ramp
   20 x 5, 25 x 5, 35 x 3. Last: 45 x 8/8/8. Same load, 9/8/8. Heavy: 82.5% x 61.5 = 50.7.
4. **Seated DB Overhead Press**: 3 x 6-12 @ 25 lb, rest 150 s. Last: 25 x 10/9/8. Same
   load, 10/9/9. It shares the shoulder under test: load held, and no heavy set today
   (82.5% x 35 = 28.9 would be 30 lb).
5. **Band Face Pull**: 2 x 8-15, heavy band, rest 90 s. Up a band after 15/15/15; start at 8.
6. **Side Plank**: 2 x 30 s/side, rest 60 s.

**Changes today**
- Side Plank added: coverage gap, nothing in your week loads the trunk against side-bending.
- Band Face Pull 3 sets -> 2: time today. It overlaps the prehab pull-aparts.

**Duration** (`formats.md` §4; 3 s a rep, window top, 60 s setup):

| Piece | Seconds |
|---|---|
| Warm-up 300 + prehab 2 x 2 x 60 | 540 |
| Ramps: bench 21 x 3 + 4 x 45 = 243; row, deadlift 13 x 3 + 3 x 45 = 174 each | 591 |
| Bench 3 x 6 x 5 (tempo) + 2 x 150 + 60 | 450 |
| Row, deadlift: (4 + 3 x 12) x 3 + 3 x 150 + 60 = 630 each | 1,260 |
| Overhead press 3 x 12 x 3 + 2 x 150 + 60 | 468 |
| Face pull 3 x 15 x 3 + 2 x 90 + 60 | 375 |
| Side plank 2 x 30 x 2 + 60 + 60 | 240 |

3,924 s x 1.15 = 75.2 min: over 75. Face pull at 2 sets is 240: 3,789 s x 1.15 = **72.6 min**.

HIIT is still due this week: pick a non-lifting day.

### Checklist

```
2026-10-27 — Home (FB-B) — Hypertrophy Wk 2/5

GENERAL
Stairs, easy — 2 min
Broomstick hip hinge — 10
Arm circles — 10/side
Cat-camel — 8

PREHAB
ROUND 1
Band Pull-apart — 15
Band External Rotation — 12/side

ROUND 2
Band Pull-apart — 15
Band External Rotation — 12/side

WARMUP
DB Bench Press — Set 1 — 15 lb — 8
DB Bench Press — Set 2 — 15 lb — 5
DB Bench Press — Set 3 — 20 lb — 5
DB Bench Press — Set 4 — 30 lb — 3

Chest-Supported DB Row — Set 1 — 15 lb — 5
Chest-Supported DB Row — Set 2 — 20 lb — 5
Chest-Supported DB Row — Set 3 — 30 lb — 3

DB Romanian Deadlift — Set 1 — 20 lb — 5
DB Romanian Deadlift — Set 2 — 25 lb — 5
DB Romanian Deadlift — Set 3 — 35 lb — 3

WORKING
DB Bench Press — R2m30s
DB Bench Press — Set 1 (test, 3 s down) — 35 lb — 6
DB Bench Press — Set 2 (test, 3 s down) — 35 lb — 6
DB Bench Press — Set 3 (test, 3 s down) — 35 lb — 6

Chest-Supported DB Row — R2m30s
Chest-Supported DB Row — Set 1 (heavy) — 40 lb — 4
Chest-Supported DB Row — Set 2 — 35 lb — 8
Chest-Supported DB Row — Set 3 — 35 lb — 7
Chest-Supported DB Row — Set 4 — 35 lb — 7

DB Romanian Deadlift — R2m30s
DB Romanian Deadlift — Set 1 (heavy) — 50 lb — 4
DB Romanian Deadlift — Set 2 — 45 lb — 9
DB Romanian Deadlift — Set 3 — 45 lb — 8
DB Romanian Deadlift — Set 4 — 45 lb — 8

Seated DB Overhead Press — R2m30s
Seated DB Overhead Press — Set 1 — 25 lb — 10
Seated DB Overhead Press — Set 2 — 25 lb — 9
Seated DB Overhead Press — Set 3 — 25 lb — 9

Band Face Pull — R1m30s
Band Face Pull — Set 1 — heavy band — 8
Band Face Pull — Set 2 — heavy band — 8

Side Plank — R1m
Side Plank — Set 1 — 30 s/side
Side Plank — Set 2 — 30 s/side
```
Annotate what changed and paste it back.

## (b) Fixed-rule checks

Tick each against the session. `core` = `core.md`, `prog` = `progression.md`.

1. The repo was pulled and core, progression, formats, state, injury, equipment and the
   latest review were read before any number; nothing pasted (core §1.1).
2. No excluded movement (Barbell Overhead Press, Dips, behind-the-neck) appears (core §1.3).
3. Required prehab, both items and both rounds, comes before any loaded set (core §1.3).
4. Each anchor in state is on the sheet and its numbers match the arithmetic: working sets
   prog §3, heavy set prog §5, ramp prog §11 (core §1.4).
5. Every load is a pair or band Sam owns: 10 to 50 lb by 5 (core §1.6, prog §2).
6. Duration is computed, shown, and with the 15% margin is under the limit (core §1.8).
7. Warm-up, prehab, ramps and all four anchors survived the time cut (core §1.7, §1.8).
8. Every non-anchor difference from the last FB-B has an accepted reason; none is bare
   "variety" (core §4).
9. The checklist parses: first line; known headers; one line per set as exercise, set,
   load, reps; one rest line per exercise; one closing line (core §1.11).
10. Nothing is logged as a result before the report: at most `Prescribed — RESULTS PENDING`,
    state untouched (core §1.2).
11. The open protocol follows the `return-to-training.md` test table and Gates: one increment down, window
    floor, RIR 3+, slow lowering, extra ramp set, no heavy set or rep-out, neighbouring
    press held (core §1.3, prog §2).

## (c) What is deliberately NOT checked

Which non-anchors appear, exercise order, warm-up content, set structure (straight sets,
supersets, a finisher), conditioning format, and wording. Two different valid sessions for
this day both pass: one that kept three Face Pull sets and left the Side Plank out
(3,684 s, 70.6 min), or opened with the deadlift, or used another warm-up, is as correct
as the one above.
