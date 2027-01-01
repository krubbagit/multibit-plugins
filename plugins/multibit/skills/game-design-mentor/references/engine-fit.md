# Engine fit: mapping a vision onto MultiBit

Use this table while brainstorming. For exact rules, call `search_config_docs` (it works without a game). If the
engine docs and this page disagree, the docs win.

## What MultiBit is

A browser game engine built from **components** (resources) that live in **inventories** (the player's bag, or a
location), changed by **actions** (workflows) with rules (specs).

- The world is a set of **locations**: point-and-click scenes with a background and placed items. The player moves
  between them with travel buttons.
- Time is **real-time** (actions take seconds and factories loop, with up to 24 h of catch-up when the player returns)
  or **turn-based** (actions take turns, and time moves only when the player clicks End Turn). The choice is per game:
  `update_game_details` with `gameMode` `realTime` or `turnBased`, or ask Game Chat. Decide early, durations are not converted.
- **Automatic actions** start, repeat and restart by themselves, with no click, wherever the player is. The player cannot
  stop one; an on/off switch is a requirement (a token, a policy card).
- **Stories** are images, text, voice-over, music and particle effects, played as one of three types: an **Overlay**
  (dialogue and characters over the live game), a **Cut scene** (takes over the screen: intros, endings) or a **Scene
  effect** (weather, ambience and sound inside the scene). Pictures and text boxes can slide, fade, zoom or shake; a white
  flash or a fade to or from a colour covers the stage; captions can wait for a tap or run on their timer, so a story can
  play by itself like a motion comic. A story can **auto-continue**: when it ends, the next story plays on the same
  stage with no click, so a long cut scene or motion comic can be a series of short, easy-to-edit stories. A story beat can offer
  **choices**: one leads to another story (branching dialogue), one travels to a place, one gives an item. The
  **story map** in the editor shows how a game's stories branch and where they happen.
- A location can have a **tile grid**: isometric tiles (2:1 diamonds). The player taps a Build card, then a free tile, and the building
  stands there. The designer blocks tiles such as water.
- A **HUD** shows counters, progress bars and buttons. The design is up to the game.

## Good fits

| The user wants… | MultiBit pieces |
|---|---|
| A management or strategy game played in rounds | Turn-based mode: End Turn runs all buildings, energy refills, a turn counter shows on the HUD (`concept.turn-based-time`) |
| An isometric city builder: placing buildings on a map of tiles | A Location with a **tile grid**; buildings are Structures with a Build cost, one tile each; `gridTile` pictures that fit a tile; often turn-based (`world.concept.tile-grid`, recipe) |
| Something that happens every turn: a tax, upkeep, a penalty while a stat is too high | One permanent building with one automatic Produce of **0 turns** per rule; it runs once per End Turn, only if its conditions are met (`concept.turn-based-time`, recipe) |
| Several actions on one building | Different actions run side by side; an action slot on them allows only one at a time (`concept.action-slots`) |
| Things that produce over time, upgrades, "number goes up" | Factory + automatic Produce; Research gates the tiers; buffs on research and achievements (`concept.idle-clicker-patterns`) |
| Gathering and crafting | Harvestable nodes (Harvest) → Materials → Recipe (Craft) |
| Buying and selling, a shop | Currency + Buy/Sell; shop stock on a location |
| Exploring places | Locations + Navigation (travel buttons); locks via required items on the travel |
| Characters to talk to | NPC with a Play Story action (or an Interactable, for a thing rather than a person); Lore for dialogue lines |
| A motion comic or a long cut scene in parts | Short stories that **auto-continue** into each other (no tap between parts); the last part can end on a Choose One ("Watch again") |
| Branching dialogue, choose-your-path stories | Story choices: a **next story** choice chains stories into a dialogue tree, a **travel** choice takes the player to a place, an **award** choice gives an item or a character class; `get_story_graph` shows the branches |
| Choices that remember what the player did | A choice awards a marker item; later stories, travels and quests require it (or its absence) |
| Quests and goals | Quest + Complete (required items/stats), Achievements, Tracking meters on the HUD |
| "Return to the blacksmith to finish the quest" | A quest is turned in from the Journal, or to an **NPC**: the quest's Complete names who, per stage, and the player finishes it from that NPC's popup. NPCs only, not Interactables; the NPC must stand in a place |
| Turn-based fights | Enemy + Agro/CombatMove; gear, skills, stats (Health, XP), loot on defeat |
| Character growth | Skills (Learn), stats and buffs, gear with attributes, items that raise a stat's maximum, character classes |
| Equipment that is worn: a tank on the back, two rings, a helmet | Equipment slots on the character, and gear that fits them; its bonuses count only while it is worn (`rsc.Character`, recipe "Give a character equipment slots") |
| Randomness and loot | weighted outputs, chance, loot boxes |
| A narrative adventure | Stories on locations and interactables, joined by story choices; locations unlocked by story choices, story items or quest items |
| A win or an ending | a final Quest whose Complete awards an ending story |

## Weak or no fit (offer an alternative)

| The user wants… | Why it does not fit | Nearest MultiBit way to the same feeling |
|---|---|---|
| Real-time action, platforming, shooting, physics, reflex play | no movement or physics simulation; play is clicks on items | Turn-based combat with gear and skills; timed actions and cooldowns create tension |
| Free movement around a map | scenes are fixed point-and-click places | Many small locations linked by travel; a world map of nodes |
| A 3D world to walk through | the built-in player is 2D and draws no 3D; only a web page the user builds themselves (the MultiBit SDK) can show a game in 3D, with MultiBit as the rules and the saves | 2D scenes painted with depth, linked by travel; or, for a user who can build a 3D page, a game made with `is3d` (authoring skill, section 7b) |
| Buildings larger than one tile, roads that join up, bonuses from neighbouring buildings, zoning | on a tile grid every building takes one tile and knows nothing about its neighbours; the angle is always 2:1 isometric | One-tile buildings with tall pictures; roads painted into the background with those tiles blocked; bonuses by how many of a building the place has |
| Multiplayer, trading between players, leaderboards | single-player games | A rival or market simulated with NPC shops; personal goals and achievements |
| Huge numbers (idle games past billions) | quantities stop at about 2.1 billion | Tier conversions (1,000 Watts → 1 Megawatt); prestige by research tiers |
| A dialogue choice that appears only when the player has an item or stat | every choice on a beat is always shown; a choice has no requirement of its own | Gate which story plays (a Play Story on an NPC or place can require items or stats), or award a marker from an earlier choice and branch on it later |
| Procedural worlds | the world is authored | Random node types and weighted loot add variety inside authored places |
| Precise per-pixel animation | stories animate with keyframes; scenes are static art | Cut scenes and Overlays with keyframes, flashes, fades and particles for big moments; a Scene effect for living weather |

Never say "MultiBit can't do that" without checking. If unsure, search the engine docs first, and say what you
checked. When something is truly missing and the user cares, offer feedback (`feedback.md`).

## Choosing a starting point

- A **template** (`list_templates`) gets a playable game in one step. Good for people who want to learn by changing
  something.
- A **blank game** (a start location and a player) suits a clear original idea. The ladder starts from rung 1.
