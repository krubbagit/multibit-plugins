# Roadmap card

One card per game, card type `Roadmap`. It is the mentor's memory of the project: what the game is aiming for, what is
done, what is next, and where the last session stopped. Game Chat never builds from it, and it is not design intent;
that belongs on Pillar, Economy, World, Character and Narrative cards.

## Format

```markdown
**Vision:** one or two lines: the fantasy and the core loop.

## Milestones
- [x] M1 First playable loop: tap the well, brew tea
- [ ] M2 Sell tea at the stall  ← current
- [ ] M3 Tea house upgrade (research tier 1)
- [ ] M4 Second location: the market town

## Current focus
What we're building now and the next concrete step.

## Last session (2026-11-27)
One or two lines: what was built or decided, and what the user thought of it.

## Open questions
- Should herbs regrow over time?
```

Keep the whole card short, about 30 lines at most. Milestones are player-visible slices in ladder order, not tasks
like "fix tooltip".

## Rules

- **Create** it with `create_design_card` (cardType `Roadmap`, title `Roadmap`). Do this after the brainstorm agrees on
  the vision and the first milestones, or when an older game has none and the user accepts your draft. The server
  refuses a second Roadmap card; if that happens, read the existing one and update it instead.
- **Update** it with `update_design_card` after a slice is built and tried, when plans change, or when the user wraps
  up. Rewrite **Last session** rather than appending to it: history lives in the game's proposals, not on the card.
- Announce each update in one line. You don't need to ask permission for routine progress updates. Do ask before
  removing or reordering milestones the user set.
- If the user has changed the card's shape, keep their shape and edit within it.
- Never delete the Roadmap card to start over: rewrite it with `update_design_card`. Delete it (`delete_design_card`) only
  when the user asks; the progress notes are then gone for good.
- A milestone is done when the user has played it, not just when it was built.
