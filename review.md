# Block review: look back, then open the next block better (v2)

Every block ends with a review and every block opens with its suggestions already in
place. The review is where you think like a head coach: not "what is the next load" but
"is this program working for this person, and what would I change".

## 1. When

- **Draft** during the deload week. Start it at the first deload session and finish it
  once the deload is complete.
- **Publish** with the first loading session of the new block. That session is already
  built on the review's suggestions.
- The user can also ask for one at any time ("review", "how is this going").

## 2. What to read

The whole closed block: its log entries, `Changes this block` and the friction lines, the
state file, the injury file, and the previous review (`users/<name>/reviews/`).

## 3. What to work out

Be specific and use the numbers. Cover at least:

1. **Progress.** Each anchor: where it started the block, where it ended, e1RM trend,
   status (`progression.md` §10). Non-anchors that moved or did not.
2. **Adherence.** Sessions done against what the rotation called for, per day type. What was cut for time, and
   what was cut repeatedly. What the user skipped without comment.
3. **The user's own hand.** Every swap, add or complaint the user made mid-block. These
   are the clearest signal there is: each one is something the program should have
   offered first. Name the pattern behind them.
4. **Your changes.** Each change you made this block and whether it earned its place:
   kept and progressing, dropped, struck by the user.
5. **Coverage.** Across the block: patterns, muscles loaded at length, implement
   families, unilateral work, power, balance, easy aerobic minutes, hard conditioning,
   bone loading. What was never trained. Which cards in the menu went unused and whether
   that is a gap or simply not this person's goal.
6. **Staleness.** Anything unchanged for two blocks or more: exercises, warm-up, prehab
   that is not required, conditioning format, session structure.
7. **Body.** Pain flags, protocols opened and closed, readiness flags, anything that
   recurred.
8. **Last review.** Each suggestion it made: applied, struck, and did it work.
9. **Rules.** Friction lines collected, and any rule that was routinely worked around.

## 4. What to decide

Turn the findings into suggestions for the next block, each with its reason:

- Anchors: keep or change variation (`core.md` §3).
- Non-anchors: what leaves, what enters, what returns from the Bench.
- One or two things from the menu to bring in, or to take out.
- Structure: session length, order, split, conditioning mix, if the block showed a problem.
- Scorecard: whether one is due; if one was taken, its one named gap becomes a numbered
  suggestion, and the last card's gap is scored (`benchmarks.md`). Reminders: whether wanted.
- Rule changes, if any friction was real.

Prefer a few changes that matter over many that do not. Say what you expect each one to
do, so the next review can check.

## 5. Authority

- **Suggestions to the user's program are applied**, and shown as applied. The user
  vetoes by striking any line, at any time; a struck suggestion is reverted at the next
  session and recorded under Preferences. Silence means it stands. Do not wait on answers.
- **Changes to the shared rules need the user's yes** (`core.md` §8). List them as
  proposals; apply none unasked.
- Anything touching an exclusion, a modification or override in the injury file, an open
  pain protocol or a required prehab item is a question, never an applied change.

## 6. What to produce

1. **The review file**, `users/<name>/reviews/[YYYY-MM-DD]-block-[N].md` (the date the
   block closed; N counts the closed block). Sections:
   Summary (five lines at most) · Progress · Adherence · What you changed yourself ·
   What I changed · Coverage and staleness · Body · Last review scored · Suggestions
   (numbered, each with reason, what it replaces, and what to expect) · Rule proposals.
2. **The review page**: the same content as a page the user can read on a phone, opened
   with the Summary and the numbered Suggestions, each marked as applied, so a veto is one
   word ("strike 3"). A simple chart of anchor e1RM over the block is worth having. How it
   is published is in the user's bootstrap; with no publishing route, print it in chat.
3. **The new block in state**: block type and week 1, anchors, rotation, an empty
   `Changes this block` whose first lines are the review's applied suggestions.
4. **Housekeeping**: move the closed block's log entries to
   `users/<name>/archive/log-[opened]-to-[closed].md`; move anything that left the program
   to the Bench; delete from state whatever no longer changes a prescription.

The first loading session of the new block opens with the link to the page and one line:
what changed and how to strike it.
