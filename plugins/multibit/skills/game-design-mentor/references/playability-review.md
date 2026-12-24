# Playability review

The goal is to find content the player can never reach, afford or finish, by reading the config and tracing it. You
do the reasoning yourself. The read tools cost no MultiBit AI credit, but a large game takes many calls, so scope the
review to what the user asked about: "the market town", "milestone 2", or "the whole game" for small games.

Run it only after the user says yes. Report what you checked as well as what you found.

## 1. Gather (exact tools, not samples)

| Need | Call |
|---|---|
| What the player starts with | `query_game_config` entity `startResources`, filter `inventory: player` (and `character`, `global`) |
| What each location holds | `startResources` with `placedOnNode: <place name>` (everything there, template items included); a capped list names the `offset` of its next page |
| Shops | `startResources` with `inShop: true` |
| All components with actions | `resources` with `hasWorkflows: true` |
| Who makes X / spends X / needs X | `resources` with `producesResource`, `consumesResource`, `requiresResource` |
| What X can be bought with | `resources` with `buyableWith` |
| Travel buttons and their locks | `resources` with `rscType: Navigation`, then `get_component_config` on each |
| One item's full rules | `query_game_config` mode `detail`, or `get_component_config` |
| Stories and where they are attached | `list_stories` (shows "unreachable" for stories attached to nothing) |
| How stories branch (choices, auto-continue links, dead ends, orphans, empty placeholders, auto-continue loops) | `get_story_graph` |
| Engine rules you are unsure of | `search_config_docs` |

## 2. Trace

Begin with the player's start inventory and the start location. Build up the set of things the player can **obtain**:

1. Everything they start with, and everything in places they can reach.
2. Repeat until nothing new appears:
   - For each action they can **run** (all of its inputs and requirements are obtainable, and the item is somewhere
     reachable), add its outputs.
   - For each travel they can take (its required items are obtainable), add the destination location and its contents.
3. Whatever is still unobtainable at the end is a finding.

Watch for these common blockers:

- **Missing source:** an input that nothing produces, sells or starts with.
- **Circular lock:** the key to a door lies behind that same door; a quest needs its own reward.
- **Wrong inventory:** an input read from the location when the item is in the player's bag (`whichInv`). Check the
  docs when unsure.
- **Unaffordable:** a price larger than anything the player can earn before they need it, or currency that nothing
  awards.
- **Draft content:** a draft workflow is hidden from players until published.
- **Unattached story:** a story nothing plays, and no story choice or auto-continue leads to.
- **Auto-continue loop:** stories that all auto-continue into each other in a ring (`get_story_graph` lists it as
  `auto-continue loop`). The player can never stop it; make one link a Choose One choice ("Watch again").
- **Empty branch:** a story choice that leads to a placeholder story with no content yet, or to a deleted place.
- **Automatic action that never starts:** a Produce with Auto Exec but without Auto Award, or in a real-time game with 0
  seconds, waits for a click. In a turn-based game 0 turns is right for a rule (once every End Turn) and wrong for production.
- **Rule on the wrong timing:** a per-turn penalty written with 1 turn checks its condition a turn before it pays, so it still
  hits a player who fixed the problem. It should have 0 turns.
- **Every condition of an automatic action** must be reachable like any other: when one is not met it does nothing and says
  nothing.
- **Quest with no Complete**, or a Complete that needs a stat nothing raises.
- **Turn-in NPC out of reach:** a quest whose Complete needs an NPC from the location (`InputResource`, `whichInv` Location)
  is finished from that NPC's popup. If the NPC stands in no place, or only in one the player cannot get to while the quest
  is active, the quest cannot be finished. Check every level of the quest: each has its own Complete. An NPC required from
  the player's inventory can never be met.

Quantities matter only roughly. "Needs 500 gold, but the only source pays 1 gold per 30 minutes" is a pacing finding,
not a blocker.

## 3. Report

Keep it short. List the blockers first, then pacing concerns, then what you checked and found fine:

> **Blocked:** "Cellar Key" has no source: no action makes it, no shop sells it, nobody starts with it. Fix: add it as
> a reward of the Cellar Door quest, or put it in the Inn's start inventory.
> **Pacing:** the Tea House costs 400 coins; the only income is 2 coins a sale. That's about 200 sales.
> **Checked:** all 4 locations are reachable; all 6 recipes are affordable.

Offer to fix the blockers through Game Chat, one proposal at a time. If the review found nothing, say what you
covered. A trace is reasoning, not a playtest, so suggest a quick play-through for anything that depends on timing.
