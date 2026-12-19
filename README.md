# Training Science: the Dug Trainer rulebook

A coach, run through Claude. Claude reads the rules in this repo plus your own private
state, builds one workout, and logs what you report back. At the end of every training
block it reviews what happened and opens the next block with improvements already applied.

This repo holds **only the rules**. Your training state, workout log, equipment and injury
notes live in your own **private** repo, which mounts this one as a git submodule at
`system/`. Nothing personal is ever committed here.

## How it is built

A small set of things is fixed: safety and pain rules, the progression arithmetic for a
few tracked lifts ("anchors"), the 4-weeks-plus-deload block, honest logging, and the
checklist format you paste back. Everything else is the coach's judgment, and every change
it makes comes with a reason.

```
core.md                 READ EVERY SESSION. What is fixed, what is the coach's call,
                        how change is justified, the menu of cards
progression.md          READ EVERY SESSION. The arithmetic: double progression, strength
                        wave, rep-outs, deloads, plateaus, missed time
formats.md              READ EVERY SESSION. Checklist, report parsing, state and log shapes
review.md               The end-of-block review and the start-of-block suggestions page

Cards, opened only when used:
exercise-library.md     movements by pattern and implement; coverage; warm-up and mobility
splits.md               full body, upper/lower, push/pull/legs
conditioning-hiit.md    hard intervals for VO2max
aerobic.md              easy aerobic minutes and the heart-rate ceiling
power-and-plyometrics.md  jumps, throws, explosive intent
balance.md              static and dynamic balance ladders
bone-loading.md         impact and heavy axial loading for bone
isometrics.md           long holds for blood pressure and for a sore tendon
kettlebell.md           swings, get-ups, cleans, carries, complexes
suspension-trainer.md   straps and rings by body angle
bodyweight-ladders.md   bodyweight progressions
mcgill-pullups.md       max-intent pull-up singles
quick-sessions.md       4 to 20 minute sessions
benchmarks.md           a scorecard every 8 weeks that names one gap to work on
return-to-training.md   the way back after a pain flag
reminders.md            opt-in phone reminders (scripts/remind.py sends them)

evidence/               research summaries and references. Not read in session
templates/              starting files for a new personal repo
examples/               a fictional user, one session, and the checks any session must pass
CHANGELOG.md            what each tagged version changed
```

## Set up your own trainer

You need a GitHub account and a Claude plan with Claude Code (claude.ai/code).

1. **Make a private repo** at github.com/new (for example `dug-trainer-<yourname>`). Tick
   "Add a README" so it is not empty.
2. **Open it in Claude Code** and start a session.
3. **Let Claude build it.** Paste this as the first message:

   > Set this repo up as my Dug Trainer from
   > https://github.com/sethgeddesxyz-star/training-science: add it as a git submodule at
   > `system/`, copy `system/templates/user/*` into `users/<yourname>/` and
   > `system/templates/personal-repo/CLAUDE.md` to the repo root, replace the
   > placeholders, commit and push to main.

4. **Train.** Start a new session and say "Gym push day" or "Home workout, 45 minutes".
   The first session runs a short intake, then starts every lift conservatively and
   calibrates from what you report. Report results in the same session; it logs and pushes.

**claude.ai Project instead of Claude Code:** copy
`templates/personal-repo/PROJECT-INSTRUCTIONS.md` into the project instructions field and
give it a fine-grained GitHub token for your personal repo (Contents: read and write).
Never commit the token.

## Updates

Your personal repo pins a version of this one. Versions are tagged and described in
`CHANGELOG.md`.

```bash
git submodule update --remote system      # take the latest rules
git commit -am "Update shared rules"
```

To pin a named version: `git -C system fetch --tags && git -C system checkout v2.0`, then
commit. `v1.5` is the last of the old procedural rulebook.

## Contributing

Rule changes are proposed as pull requests here. A good one says what changed and why
(the study, or the session that exposed the gap), keeps cards short, and contains no
personal data.

This is training software, not medical advice. Anything involving pain goes to your own
injury protocol and, where it persists, a clinician.
