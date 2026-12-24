# Progression: the numbers (v2)

This is the one part of the program that is arithmetic. Apply it exactly to **anchors**
(`core.md` §3). For non-anchors use §3 whenever a loaded movement repeats; otherwise set
them by judgment inside the block's intent (§5).

## 1. Effort and e1RM

| Reported | RIR |
|---|---|
| easy | 4 |
| good | 2.5 |
| *(silence)* | the session's target RIR |
| hard | 1 |
| failed | 0 |

`e1RM = load x (1 + (reps + RIR) / 30)`. Valid only for working or rep-out sets with
reps + RIR <= 12 and RIR <= 4; never from warm-up, deload or endurance-block sets. Session
e1RM is the best valid set. The stored e1RM is the best session value on record for that
variation: an ordinary session below it does not lower it. Only a rep-out score (§5), a
reset (§3, §10) or missed time (§9) brings it down. Each anchor variation keeps its own
thread.

## 2. Loads and calibration

Round every load to the nearest increment the equipment makes, down on a tie. The
Hypertrophy opening estimate (§5) and calibrations always round down. A loaded movement with no state is a
**calibration**: conservative load, labelled as such, last set a rep-out capped at RIR 2
(stop earlier if form breaks). Next load = e1RM from that set, inverted for the next
session's reps and RIR, rounded down, and never more than +25% in one step. Bodyweight,
strap and ladder movements calibrate by step, not by rep-out, and nothing under an open
pain protocol takes a rep-out.

## 3. Double progression

Rep windows: compounds 6-10, accessories and isolation 8-12 (wider in a Hypertrophy block,
§5). A window written on a lift in state (after a fallback, say) outranks these defaults. After each session, in this order:

1. **Any set below the window floor, or "failed":** failCount +1. At 1, repeat the load.
   At 2 consecutive: drop the window by 2 at both ends and add a set (max 5), reset the
   count. If the floor would go below 4: reset to 90% of the load, default window, 3 sets.
   *Exception:* if the only available step up was 25% or more and the first session at it
   lands below the floor, hold the load and rebuild reps; no fail is counted that once.
2. **All sets at the window top, effort not "easy":** next increment, reps back to the
   floor. No heavier load available: §8.
3. **All sets at the top and "easy", or reported "too light":** if every set was within a
   rep of the top, take the next increment now. Otherwise hold the load and aim for the top.
4. **Inside the window:** same load, at least one more total rep.

A load that did not rise on a "hard" or "failed" session adds 1 to stallCounter; 3 marks
the lift stalled. Any load increase clears it.

**Same-day overshoot.** If the session is running clearly harder than its target, take 5%
off the remaining loads for today only. State is unchanged.

## 4. Block types

| Goal | Rotation |
|---|---|
| Build muscle | H, H, S |
| Get stronger | S, S, H |
| General fitness | H, S |
| Conditioning | H, S, E |

Four loading weeks, then a deload. A "week" is one pass through the lifting day types, not
a calendar week. Loading may run a fifth week when every anchor is progressing and effort
is on target, once; never more than six weeks without a deload.

## 5. What each block asks for

**Hypertrophy.** Anchors on double progression (§3), windows 6-12 compounds and 8-15
isolation. Target RIR by week: 3, 2, 1-2, 0-1 (compounds never below 1). Volume starts
near 11 hard sets per muscle a week and climbs about 2 a week, cap 20. Each anchor with an
e1RM also takes one heavy maintenance set, 4 reps at 82.5% e1RM, before its working sets.
Rest about 150 s compounds, 90 s isolation.

**Strength.** Anchors run the wave; the last working set each week is a rep-out capped at
RIR 1 (RIR 2 where state says so for a lift; never to failure; any pain or stop rule ends
it unscored).

| Week | Sets x reps | % e1RM | Rep-out target | Rest |
|---|---|---|---|---|
| 1 | 4 x 5 | 77.5 | 5 | 180 s |
| 2 | 4 x 4 | 82.5 | 4 | 210 s |
| 3 | 5 x 3 | 85 | 3 | 240 s |
| 4 | 3 x 2, then one set at 85% | 87.5 | 3 (on the 85% set) | 270 s |

Score the rep-out: `delta = reps + (cap - 1) - target`, then multiply the stored e1RM:

| delta | >= +5 | +4 | +3 | +2 | +1 | 0 | -1 | <= -2 |
|---|---|---|---|---|---|---|---|---|
| x | 1.03 | 1.02 | 1.015 | 1.01 | 1.005 | 1.00 | 0.98 | 0.95 |

When delta >= 0 also compute e1RM from the rep-out set itself and keep the larger. Next
week's load is next week's % of the new e1RM. A rep-out below target is scored by this
table and is not a §3 fail.

*An anchor with no valid e1RM* runs the same sets and reps from its banked load, stepping
by the rep-out: delta <= -2 one increment down, -1 hold, 0 to +2 one up, +3 or more two up.
Its week 4 rep-out runs at the week 3 load. Record the rep-out's e1RM so it has one next block.
A lift with no load step to take (bodyweight, a ladder, the last rung of a machine) keeps
the wave's sets and progresses by its ladder or by reps on the rep-out.

*Coarse equipment.* If a lift's load steps are so wide that the wave's weeks round to the
same load, run it on the no-e1RM path, or pick a finer-stepped variation at the block open.

Non-anchors in a Strength block: fewer and heavier, about 4-8 sets per muscle a week at
6-10 reps.

**Endurance** (optional, 3-4 weeks). 2-3 sets of 12-20 at 40-60% e1RM, RIR 0-2, rest
30-90 s. e1RM is not updated.

**Opening a block.**
- Into Strength: anchors with an e1RM take the wave; others take the no-e1RM path above.
- Into Hypertrophy after Strength: opening load = `e1RM / (1 + (reps + 3) / 30)`, rounded
  down, at 7 reps for compounds and 9 for isolation. The week 4 peak load is not a
  hypertrophy working weight. Week 1 confirms the estimate.
- The same block type again after a deload: Strength resumes at 97.5% of pre-deload
  loads, Hypertrophy at 100%.
- An anchor variation returning from the Bench opens from 90% of its last e1RM (or last
  load); the missed-time table is not stacked on top.

## 6. Reactive deload

Deload now, whatever the week, when: an anchor's e1RM is regressing (§10); two or more
anchors have fallen for 2 weeks running; two consecutive sessions ran 1.5 RIR harder than
target across the board; or readiness flags on 3 of the last 4 lifting sessions. A reactive
deload in week 1 or 2 also trims the next block's volume by 1-2 sets per muscle a week.

## 7. Deload

Half the sets (round up), about 65% of the working load, the same rep targets, RIR 4 or
more, no rep-outs. On assistance machines more assist is the lighter direction: step one
rung easier. Hard conditioning keeps its intensity at half the volume.

The deload is complete when **every lifting day type has had one deload session** and
**at least 5 days have passed** counting the first deload session as day 1. Any session
inside that window is a deload session. Day 7 is the ceiling. The deload week is also the
place for a change of pace (a kettlebell or strap session at deload effort counts for the
day type whose patterns it covers), for a due scorecard (its strength checks get a day
of their own at the end, `benchmarks.md`), and for the block review.

## 8. Ceiling

A lift is at its equipment ceiling only when paired implements, mixed implements, worn
load and a unilateral version are all exhausted. Then progress, one step at a time and in
this order: a wider rep window (to 15, then 20); more sets (to 5, not after a "hard"
session); a harder or unilateral variation; tempo (3 s lowering, then a 2 s pause at the
stretch, then one-and-a-half reps); and last, rest-pause or a drop set on the final set.
Never shorten rest to progress. After a failure, deload or layoff, step back down this
list instead of dropping load.

## 9. Missed time

| Days since the lift was trained | Load | Also |
|---|---|---|
| 10-17 | x 0.95 | |
| 18-31 | x 0.90 | one set fewer the first week |
| 32-60 | x 0.80 | restart counters |
| 61+ | x 0.70 | re-onboard: first week is a ramp |

A lift at its ceiling steps down §8 instead. Ladder movements step down one rung after 14
days and two after 30.

## 10. Plateau

Compare an anchor's best e1RM of the last 3 weeks with the 3 before: up 0.5% or more is
progressing; within 2.5% is stalled; lower is regressing. Fewer than 4 of 5 sessions
attended means not enough data. In a Hypertrophy block the falling RIR target hides
progress in e1RM, so also count load x reps: more total reps at the same load is progress. Response, one step per block: under 4 weeks since a
deload, deload; stalled after a recent deload, reset to 90% and rebuild; stalled two
blocks, change the variation or the rep window at the block open. Most anchors stalled
across blocks: cut weekly volume 20% if recovery is poor, or add 2-4 sets per muscle if
recovery is fine and volume is under 15.

## 11. Ramp

Before the first heavy lift of each main pattern in the session: about 40% x 5, 60% x 5, 80% x 3 of the working
load, 45 s apart, skipping any step that rounds onto another. Bodyweight work needs none.
