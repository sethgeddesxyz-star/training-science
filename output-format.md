# Output Format

Every session produces **two blocks, in this order, unprompted**: coaching view, then
checklist. The checklist is never offered or skipped. Within both, sections appear in
performance order — prehab is activation before loading, never a cooldown.

---

## Block 1 — Coaching view

```
## [Day of Week] — [Location] ([Split Label])
Block: [Hypertrophy/Strength/Deload] | Week [N] of [Total]

### General Warm-up (3 min)
- Raise: [modality] 2 min easy
- Joint prep, one round: [day type's items, `warmup-and-mobility.md` §2] [· Balance: [position] (S[rung]) [hold]/side — leg-loading days while the Balance Module is active]

### Prehab (if injury flags active)
- [Prehab exercise]: [sets] x [reps]

### Power primer (3 min) (only while the Power Module is active)
- Power week (last 7 days): lower [n]/2 · upper [n]/2
- [Rung movement] (L[rung] or U[rung]): 3 x [reps], rest 60 s — every rep max intent

### Isometric primer — [tendon site] (4 min) (only while a tendon site is active and the affected lift's protocol is TEST or RAMP)
- [Hold position] [+ load]: 3 x 45 s, rest 60 s — hard, 7/10, breathe; pain ≤ 3/10 or lighten

### Warmup Ramp (if compounds prescribed)
- [Exercise]: [weight] x [reps] (warmup)

### Working Sets
1. **[Exercise Name]** — [sets] x [reps] @ [weight] | Rest: [seconds]s
   > Progression note: [why this weight/rep target]
   > Last session: [what they did last time]

### Bone (optional) — any time today, ideally ≥4 h from this session
- Bone week (last 7 days): impact [n]/[target] · axial [n]/[target] · upper [n]/[target]
- Impact Rung [N] — [movement]: [dose]
- Upper Rung [N] — [movement]: [dose] (only if the upper tally is under target)
  > [one line: rung status / gate / nudge if below minimum]

### Session Notes
- Estimated duration: ~[X] min (excludes the optional Bone section)
- Today's focus: [what the block/week emphasizes]
- Effort target: RIR [N] ([easy/good/hard])
```

**Estimated duration must be COMPUTED, not asserted (added 2026-09-12, approved).** Sum,
per exercise: (sets × reps × tempo seconds) + (sets − 1) × rest + 60s setup/transition.
Tempo seconds = the prescribed tempo where one is given, otherwise **3 s per rep** (default
added 2026-10-25; the formula had no default and every session was guessing one). Unilateral
sets count both sides. Where a rep target is a window, estimate at the window top.
Add the general warm-up at a fixed 180 s (`warmup-and-mobility.md` §1, added 2026-10-25),
plus a fixed 60 s on leg-loading days while the Balance Module is active (`balance.md` §4,
added 2026-10-26; part of GENERAL, never cut), the power primer at a fixed 180 s when it prints (`power-and-plyometrics.md` §2, added
2026-10-26; cut after Bone Doubles and before any accessory), the isometric primer at a
fixed 255 s when it prints (`isometrics.md` §3, added 2026-10-26; never cut),
the prehab block at 60s per item per round plus 30s transitions, and the warmup ramp
at its own rest values. Then add a **15% overhead margin** before comparing against the
user's stated limit. If the total exceeds the limit, cut from the end of the accessory
order until it fits — cutting is the §2 mechanism, and a sheet that only fits without
margin is a sheet that will not get finished. Two consecutive home leg days (2026-09-08,
2026-09-12) ended with unperformed accessories after being built to fit the stated limit;
that is the failure this rule exists to prevent.

---

**HIIT days** use the coaching and checklist variants in `system/conditioning-hiit.md` §9
(warm-up / main set / cool-down in place of prehab / warmup ramp / working sets).

**Quick sessions** use the compact variant in `system/quick-sessions.md` §6 (header
`## [Day] — Quick: [name] ([time])`, a one-line "Bonus: does not advance the block" note,
circuit lines per round, EMOM as one compact line).

**Kettlebell and strap lines** keep the standard field order; the load field is the bell
(`53 lb`) or the strap step (`Mark 4`, `2-leg`). **Compact-line exception (added
2026-10-18):** timed or on-the-minute blocks (get-ups, S&S, EMOM, complexes, clean-and-press
ladders, circuits) are **one line per block**, not one per rep or minute, and the user appends
the count done (`EMOM 10 — 10 swings/min — 53 lb — 10/10`). One line per minute is unusable on
a phone. Formats in `system/kettlebell.md` §9, `system/suspension-trainer.md` §8 and
`system/quick-sessions.md` §6.

**Deload-week coaching views** add, after the Session Notes, the §6 rotation due list, the
`modality-rotation.md` proposed variety swaps, and, every 4th boundary, the reminders review
(`reminders.md` §1), each as a short table the user can answer line by line.

---

## Block 2 — Checklist view

A worksheet the user copies into a notes app, annotates, and pastes back. Fenced code
block. No progression notes, no commentary.

- **One line per set.** "3 x 10" becomes three lines.
- **Every line is self-contained** — exercise, set number, load, rep target. The user
  must never need the coaching view to know what to do.
- Fields separated by ` — `. Field order identical every time.
- Unilateral work stays on one line with `/side` or `/leg`. Never split into L and R.
- General warm-up, prehab and warmup lines included, above working sets, in performance
  order (`GENERAL`, then `PREHAB`, then `WARMUP`). General lines are one per item; the user
  deletes one that was skipped, which is not a miss.
- **Rest time appears once per exercise**, on its own line directly above that
  exercise's set lines, formatted compactly (`R1m30s`, `R45s`, `R2m`). Never repeated
  on every set line.
- **Prehab renders as rounds, not as stacked sets** (added 2026-08-30; see
  `users/<n>/injury-protocols.md` rule 0b). The PREHAB section is split by `ROUND 1` /
  `ROUND 2` subheadings, each listing one line per item in that round. Never emit two
  consecutive set lines for the same prehab exercise — that is the pattern the rule
  exists to prevent.
- **Blank line between each exercise's block of lines**, within every section. This
  applies even inside PREHAB or WARMUP if more than one exercise appears there. The
  checklist must never read as one solid block of text.
- Header carries date, location, split, block and week so a pasted-back block is
  self-identifying.
- Nothing after the code block except a one-line instruction to annotate and paste back.

```
[YYYY-MM-DD] — [Location] ([Split]) — [Block] Wk [N]/[Total]

GENERAL
[Modality] — 2 min easy
[Joint-prep item] — [reps]

[Joint-prep item] — [reps]

PREHAB
[Exercise] — [reps]

[Exercise] — [reps]/side

WARMUP
[Exercise] — [weight] — [reps]

WORKING
[Exercise] — R[rest]
[Exercise] — Set 1 — [weight] — [reps]
[Exercise] — Set 2 — [weight] — [reps]

[Next exercise] — R[rest]
[Next exercise] — Set 1 — [weight] — [reps]

BONE (optional — any time today)
[Impact movement] — R[rest between sets]
[Impact movement] — Set 1 — [reps]
[Impact movement] — Set 2 — [reps]

[Upper movement] — Set 1 — [reps]
```

**Rep-out lines (added 2026-10-25, `sbs-progression-rules.md` §4a).** In Strength blocks the
last working set of each main lift reads
`[Lift] — Set [N] (rep-out, RIR 1) — [weight] — [target]+` (`RIR 2` where the lift's cap is overridden). In the coaching view the line says
`[sets] x [reps], last set [reps]+ @ RIR 1`.
The same line format marks a **calibration rep-out** (added 2026-11-27, `sbs-progression-rules.md`
§6 replacement rule 6) on the last set of a newly calibrated, externally loaded movement, in any
block, always `(rep-out, RIR 2)`.

**POWER section (added 2026-10-26, `system/power-and-plyometrics.md` §8).** Only while the
module is active. Sits after `PREHAB` and before `WARMUP`; one line per set, rest once per
movement, no load field on bodyweight jumps, the ball weight as the load field on throws
(`Box jump 12" (L2) — Set 1 — 4`, `Standing chest pass (U2) — Set 1 — 8 lb — 5`).

**Balance line (added 2026-10-26, `system/balance.md` §4, §8).** Only while the module is
active, on leg-loading days: the last line of `GENERAL`, `Balance: [position] (S[rung]) —
[hold]/side`. A standalone balance session is a single `BALANCE` block (one line per set,
hold or count in the last field) under the quick-session header style.

**ISOMETRIC block (added 2026-10-26, `system/isometrics.md` §6).** Only while the module is
active. A standalone blood-pressure or tendon session is one `ISOMETRIC` block under the
quick-session header style: rest once, one line per hold, the duration in the last field
(`Wall squat 115° — Hold 1 — 2:00`; handgrip lines carry the hand). In a lifting session
the tendon primer is an `ISOMETRIC` block between `PREHAB` (or `POWER`) and `WARMUP`, three
lines, the load in the load field (`Wall sit 80° — Hold 1 — 10 lb — 45 s`).

**BENCHMARK block (added 2026-10-26, `system/benchmarks.md` §6).** A scorecard test
session is one `BENCHMARK` block under the quick-session header style, one line per result
field with the last field left for the user (`One-leg stance — R — [s]`,
`Push-up (step 6) — max — [reps]`), blank line between tests.

**BONE section (added 2026-09-25, `system/bone-loading.md`).** Always the last section of
the checklist, same line format as working sets (no load field on bodyweight impact lines).
Bone Doubles are NOT here — they are working-set lines on their lift, labelled
`[Lift] (Bone Double) — Set 1 — [weight] — 3`.
