# Return to training (card)

The way back for one lift after a pain flag: a lighter test, a stepwise ramp to the old
load, and what happens if the test fails. The user's `injury-protocols.md` wins wherever
it is more conservative.

## Gates

- **Gate:** Only the user's words open a protocol. Never diagnose, never name a tissue.
- **Gate:** Any sensation on the lift, during or after, is a fail. Never push through pain to finish a test or a ramp.
- **Gate:** A lift under protocol takes no rep-out, no maintenance set, no heavy bone doubles and no power work, in any state but CLOSED.
- **Gate:** In the session that opens a protocol and in the test session, every other lift loading the same joint holds its load, even on a clean session. Required prehab still runs in full.
- **Gate:** Fail the test twice (pain on two sessions running) and the lift is EXCLUDED for at least one full block.
- **Gate:** 3 protocols on one joint within 2 blocks, or a failed re-entry: say so in one line, note it in the injury file, and leave the lift out until the user reports a clinician's clearance.
- **Gate:** Re-entry happens only on the user's ask or yes, never on the coach's initiative.

## Protocol

```
OPEN -> TEST -> RAMP -> CLOSED
          |
          +-> EXCLUDED -> RE-ENTRY (a TEST again) -> RAMP -> CLOSED
```

A protocol is per lift. A joint is "open" while any lift on it is in any state but CLOSED.

| State | What it means | What the lift does next |
|---|---|---|
| OPEN | pain reported on it this session | stop it today; its next session is the test |
| TEST | the test session is due | see below |
| RAMP | test passed | one increment per session back to the pre-flag load |
| CLOSED | clean at the pre-flag load | normal progression resumes where it stopped |
| EXCLUDED | failed the test | out for at least one block; a pain-free substitute in |
| RE-ENTRY | the excluded lift returning | a test at 0.80 x the pre-flag load, then the ramp |

**The test session**

| | Value |
|---|---|
| Load | one increment below the pre-flag load, two if one increment is under 10%. Re-entry: 0.80 x pre-flag, rounded down |
| Sets | as the block prescribes |
| Reps | the window floor, RIR >= 3 |
| Tempo | 3 s lowering, 1 s pause at the hardest point, no bounce |
| Ramp | as normal, plus one set of 8 at 40% |
| Ladder movements | one step down, start target, 3 s lowering |

Pass: nothing reported on the lift that day or the next (silence is a pass). Fail: any
sensation. Test sets update no e1RM and no fail or stall count.

**The ramp.** One increment per session. Reps at the window floor, RIR >= 2, normal tempo
from the second ramp session. Counters frozen; a lower e1RM never overwrites the stored
one. A sensation: back to TEST at the last clean load. A second in the same ramp:
EXCLUDED. A clean session at the pre-flag load closes it. A ramp carries on across a
block open.

**Exclusion.** Substitute at once: same pattern, pain-free, started as a calibration,
inheriting nothing. After one full block pain-free on the substitute and in daily life,
the lift may come back by re-entry.

**Neighbours, by joint.** Shoulder: horizontal and vertical pushes. Elbow: pushes and arm
isolation. Back: hinge, squat, carries, rows. Knee: squat, hinge, lunges. Ankle: impact,
calves, lunges.

## Defaults

- The substitute is the nearest variation of the same pattern the user can do without the sensation.
- A named tendon may add holds beside this protocol (`isometrics.md`); they never change its state.
- A pain report is not a readiness flag, and the reverse.

## State

One block per protocol under Open protocols; append to the log line each session on the lift:

```
[joint, side] · [lift] · opened [date] · state [OPEN|TEST|RAMP|EXCLUDED|RE-ENTRY]
  pre-flag: [load x sets x window] · next: [load x sets x reps, tempo, RIR]
  log: [date] opened · [date] test pass · [date] ramp 35->40 · ...
```

On CLOSED, write `closed [date]` and remove the block at the next block review.
