# Playability review

The goal is to find content the player can never reach, afford or finish. Start with `review_game_balance`, which checks
the whole game in one call. Then trace by hand only what it does not cover. None of this costs MultiBit AI credit.

Run the tool on your own after a build phase. Ask before you do the longer trace by hand: a large game takes many
calls, so scope it to what the user asked about ("the market town", "milestone 2"). Report what you checked as well as
what you found.

## 0. Run the tool first

Call `review_game_balance` with the `gameConfigId`. Read the report like this:

- **Each finding is a fact of the config, and it may be intended.** A secret place, a quest that is only a note, or a
  stat the player can lose for good may be the design. Compare it with the design cards or ask, before you change anything.
- **A Blocker concerns that one quest,** not the whole game.
- **"No findings" does not mean the game is balanced.** The tool reads the rules, it does not play, and it assumes the
  best case. Whether something is fun, fair or affordable in time is still yours to judge.
- **New notes.** `produced_never_read`: the game gives an item that no workflow, buff or HUD row uses (the player may still see it).
  `deadline_in_text`: a quest or achievement text mentions a turn, and the engine has no turn limit; the note lists automatic
  workflows that work against the goal. `recurring_cost`: while its conditions hold, an automatic workflow takes something from a player who
  has an item, and no action takes that item away. Something else may still end the cost. All three may be
  intended. `impossible_requirement` also reports a workflow that needs more copies than the whole game holds.
- **`ESTIMATES (models, not facts)`** (`tries_for_item`): runs of one workflow until a random item is there, at a 50, 90 and 99
  percent chance, under the assumptions printed with it. It is arithmetic on the odds, not a fact about play. It does not give turns
  or minutes. Quote it as an estimate.
- **`PLAY DATA` and `Saves:` lines:** counts from real saves, not causes. They show where to look, never why. First read the line that
  says how many saves are older than the latest change. A low count can mean hard, hidden, skipped or that players left earlier.
  Never tell the user that players "gave up". Below 10 players from outside the team nothing is shown.
- **The tool cannot tell you** the earliest winning turn, whether an option is mandatory, or whether a deadline is enforced by
  nothing. Do not claim any of these from a report. Trace by hand, and confirm by playing.
- **`NOT CHECKED` and `NOT MODELLED` are your list for the trace by hand.** Prices and the order in which things are
  used up are always on it; fights, cooldowns, waiting times, action slots, turn counts and odds without an estimate when the game
  uses them.
- **To doubt or understand a finding,** call the tool again with `target` set to the component: it lists everything that
  gives it, reads it or changes its stats, and whether each one runs. `check` narrows the report to one check.
- **Places:** travel is authored with nav components. A place no nav component or travel action leads to is reported,
  unless the HUD has a Travel button or the player can get to a "Menu: Travel" item, because then the map leads there.

The tool does not look at how stories branch (use `get_story_graph`), or at the timing of automatic actions (section 2).

If the tool is not in your tool list, the agent is older. Then do the whole review by hand with sections 1 and 2.

## 1. Gather for the trace by hand (exact tools, not samples)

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

## 2. Trace by hand

After the tool, trace only what it named as not checked or not modelled, and what the user asked about. Without the tool,
trace everything.

Begin with the player's start inventory and the start location. Build up the set of things the player can **obtain**:

1. Everything they start with, and everything in places they can reach.
2. Repeat until nothing new appears:
   - For each action they can **run** (all of its inputs and requirements are obtainable, and the item is somewhere
     reachable), add its outputs.
   - For each travel they can take (its required items are obtainable), add the destination location and its contents.
3. Whatever is still unobtainable at the end is a finding.

Watch for these common problems. The tool finds a missing source, a circular lock, a wrong inventory, a draft source, a
quest that cannot complete and a stat nothing raises; the others are yours to check:

- **Missing source:** an input that nothing produces, sells or starts with.
- **Circular lock:** the key to a door lies behind that same door; a quest needs its own reward.
- **Wrong inventory:** an input read from the location when the item is in the player's bag (`whichInv`). Check the
  docs when unsure.
- **Unaffordable:** a price larger than anything the player can earn before they need it, or currency that nothing
  awards.
- **Draft content:** a draft workflow is hidden from players until published. Exceptions, which the game client still
  starts: a place's Travel from the map, the PlayStory of a story the player has, and Build, Learn and Research cards.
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

Leave out findings the user confirmed as intended. Offer to fix the blockers through Game Chat, one proposal at a time,
then run the tool again. If the review found nothing, say what you covered, not that the game is balanced. Neither the
tool nor a trace is a playtest, so suggest a quick play-through for anything that depends on timing.
