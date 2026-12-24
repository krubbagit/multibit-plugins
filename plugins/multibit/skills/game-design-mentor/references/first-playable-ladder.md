# First-playable ladder

Each rung is one small slice that can be played as soon as it is built. Climb in order and skip rungs that don't fit
the design. After each rung, give the user a play link, ask them to try it, and tune before climbing further. The same
idea applies to any genre: **the player must be able to reach and use everything that exists.**

## Every game: rung 0

- The start location has a background, and the player character exists (`get_game_info`).
- Exactly one obvious first action in the start location.

## Idle / incremental

1. One clickable producer, for example "Tap the well: +1 Water", with a HUD counter.
2. Something to spend it on: a Factory built with Water that produces on its own (an automatic Produce: it starts as soon as
   it is built).
3. A second resource and a converter (Water + Herbs → Tea). This adds the first decision.
4. One upgrade tier, gated by a Research the player buys.
5. A goal meter on the HUD and a win Quest with an ending story.
6. Then widen: more tiers, milestone bonuses, a second location.

## Tycoon / crafting economy

1. Gather one Material from a Harvestable node.
2. One Recipe that turns it into a product.
3. Sell the product for Currency at a shop.
4. Buy a better tool, or a Factory that automates step 1.
5. A second product line with a shared input. This creates tension over the scarce input.
6. Then widen: new locations with new materials, research, contracts as Quests.

## Turn-based management

1. Turn-based mode, one Factory that produces on its own every turn (automatic Produce, 1 turn), and the End Turn button.
2. One stat that matters (Approval, Unemployment) on the HUD, and one action that spends the Factory's product to improve it.
3. One rule that runs every turn (an automatic Produce with 0 turns, `engine-fit.md`): now ending the turn is a decision.
4. A second Factory that competes for the same input, or raises the stat the rule watches.
5. A goal and an ending: a Quest or an Achievement on a count (there is no built-in turn limit or game over).
6. Then widen: policies as on/off tokens, research, events told as stories.

**An isometric city builder** is this ladder on a tile grid. Before rung 1: one Location with an approved background, a small tile grid
(8x8 is plenty) with the water and roads blocked, and one building with a `gridTile` picture that the player builds by tapping a tile. Check early that
one-tile buildings without neighbour bonuses are enough for the idea (`engine-fit.md`).

## RPG / combat

1. The player character with Health, plus one weak enemy reachable from the start.
2. Winning drops loot (XP or an item). Losing has a clear consequence.
3. Gear the player can buy or find that changes the fight.
4. A first Quest ("defeat 3 wolves") with a reward.
5. A second location with a tougher enemy, unlocked by the quest or by gear.
6. Then widen: skills, classes, bosses, loot boxes.

## Story / point-and-click adventure

1. One location with an intro story that plays on arrival.
2. One interactable character with a line of dialogue (a story).
3. An item the player finds that a character wants (Quest + Complete, turned in to that NPC).
4. Handing it in unlocks the travel to a second location.
5. A second location with its own story beat.
6. A first branch: a story beat with two choices, each leading to its own short story (or one travelling to a
   place).
7. Then widen: more chapters, side quests, an ending story. A long intro or ending can be a few short stories that
   auto-continue into each other (no tap between them).

## When the user wants to jump ahead

Name what the requested content depends on:

> "A dragon boss needs a fight system and gear first. Rung 1 gets you a fight today."

Then offer to build toward it, or add it to the Roadmap as a later milestone. Never build the dragon first.
