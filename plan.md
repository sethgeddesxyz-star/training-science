# training-science: plan

Public shared rulebook for Dug Trainer. Personal repos mount it as a submodule at
`system/`. Nothing personal is committed here. No deploy: commit and push to main.

## Where it stands (2026-12-14, v2.0)

The rulebook was rewritten from a deterministic procedure (about 490 KB, v1.0 to v1.5)
into a short core plus cards (about 125 KB of rules, 27 KB read per session). See
`CHANGELOG.md` v2.0 and `README.md` for the layout.

Design, in one paragraph: a few things are fixed (`core.md` §1: safety and pain, anchor
arithmetic, block shape, honest logging, paste-back formats). Everything else is the
coach's judgment, and every change it makes carries a reason (`core.md` §4). The block
review (`review.md`) closes each block, opens the next with suggestions already applied,
and scores the previous review. That loop, not more rules, is how the program improves.

## Working rules for this repo

- A new rule earns its place only if a skilled coach could not safely re-derive it. Safety
  gates, doses, ordered ladders and formats that tooling reads qualify. Procedure does not.
- Cards keep the shape: Gates, Dose, Ladders, Defaults, Ways to use it, State. No dated
  notes, no citations (those go in `evidence/`), no section-number cross-references.
- Before adding a rule to fix a bad session, ask whether the block review would have
  caught it. Prefer a line in `review.md` section 3 over a new fixed rule.
- Never a user's name, load, log or injury in any file here.
- A change to `progression.md` or `formats.md` re-checks `examples/golden-session.md`.

## Open items

- [ ] After the first two block reviews on v2 (first expected around 2026-12-24), read
      them and prune or tighten `review.md` from what they actually produced.
- [ ] `scripts/remind.py` fires a reminder whose time falls inside evening quiet hours
      (it only holds early-morning times). Fix or document.
- [ ] Add a `training-science` row to `~/.claude/references/projects.md`, and note there
      that `DugTrainerClaude` is now cloned on sethlap.
- [ ] Candidate cards, if wanted: bands, a prehab hotspot library, rucking, jump rope.

## History

v1 session notes (2026-10-25 gap closing, 2026-10-26 modules) are in git history before
tag `v1.5`.
