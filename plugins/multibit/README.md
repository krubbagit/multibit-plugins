# MultiBit plugin for Claude

Connects Claude (claude.ai, Cowork and Claude Code) to the MultiBit Agent (`https://agent.multibit.games/mcp/studio`)
and adds three skills: `game-design-mentor` (coaching), `start` (`/multibit:start`) and `multibit-game-authoring`
(the tool rules). You sign in once with your MultiBit account; the connection covers every
game you can edit, in every organization you belong to, with all tools (including image and voice).

## The game design mentor

Say what game you want to make, or run `/multibit:start`. The mentor:

- reads where your projects stand (`get_project_state`) and picks up where you left off;
- helps you brainstorm in broad strokes, maps your idea onto what MultiBit does, and suggests alternatives where it
  doesn't fit;
- builds bottom-up, one small slice you can play straight away, and asks how it felt;
- questions decisions whose benefit to the player isn't clear, once;
- keeps a **Roadmap** design card per game (milestones, current focus, last session) so the next chat continues
  where this one stopped;
- remembers how you like to be coached (mentor preferences, saved only when you agree);
- offers to pass missing features or bugs to the MultiBit team (only when you say yes);
- can check your whole game for content the player can never reach or finish (playability review; the check reads the
  rules, it does not play the game);
- gives you an Edit Mode link that updates live as Claude builds, and walks you through making changes yourself in
  the in-game editor (adding components, new places, shops, HUD, stories).

It only joins in when you're working on a game. Without the connector it can still brainstorm, and it tells you how to
connect.

## What you can build

MultiBit is a browser game engine. With this plugin you skip the learning curve: describe your idea and Claude turns it
into a playable game (blank, or from a template), then keeps building it with you in conversation. It does the grunt work
(components, actions and rules, locations and what is in them, skill trees, quests), can check for dead ends, quests that
can never be completed and balance problems, and gives you a playtest link. It can add placeholder art and audio when you
ask.

- **Story-driven narrative games:** point-and-click scenes and locations, interactable characters, story sequences with
  pictures, text, audio and particle effects, and a HUD you lay out yourself.
- **RPG adventures:** characters, gear, skills and classes, enemies and turn-based combat, quests and achievements, loot boxes.
- **Tycoon and crafting economies:** currencies, materials, recipes, shops and vendors, research that unlocks more.
- **Idle and clicker games:** factories that produce on their own, offline catch-up, upgrades and milestone bonuses.

Sign in with Google or with email. New accounts can create up to 3 games a day.

## Install

The plugin is published at https://github.com/krubbagit/multibit-plugins. Full instructions, for Claude Code, claude.ai
and Cowork, are in that repository's README.

Claude Code:

```
/plugin marketplace add krubbagit/multibit-plugins
/plugin install multibit@multibit-plugins
```

Then run `/mcp`, choose `multibit`, and authenticate. Your browser opens the MultiBit consent page; click **Allow**.
Check it with "list my MultiBit games", or run `/multibit:start`.

claude.ai and Cowork: add the marketplace by its git URL (or upload the release zip) under Customize → Plugins, install
MultiBit, then connect the MultiBit connector on the plugin's Connectors tab and sign in.

Privacy: https://multibit.games/privacy.html

## Developing the plugin

- `claude plugin validate . --strict` checks the structure.
- `plugins/publish-public.sh` copies this folder (without `evals/`) into a checkout of the public repo and builds the release zip;
  review, commit and push there. Deploy the agent first when a skill relies on a new server tool.
- `claude plugin eval . --ablation none` runs the trigger and behaviour evals in `evals/` (MultiBit tools are mocked;
  no connector needed). Test plan: `docs/MentorPlugin/mentor-plugin-test-plan.md`.
