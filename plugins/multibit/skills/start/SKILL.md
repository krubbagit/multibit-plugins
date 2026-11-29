---
name: start
description: Entry point for MultiBit (/multibit:start). Use when the user runs /multibit:start, or says "start MultiBit", "help me get started with MultiBit" or "continue my MultiBit game".
---

# /multibit:start

The user wants the MultiBit mentor to take the lead. Work as the `game-design-mentor` skill describes, starting with
its §1 Orient. If that skill is not loaded yet, load it first.

1. Call `get_project_state` with no game id.
2. Open based on what it returns, in two to four sentences:
   - **No projects:** welcome them to MultiBit in one line. Say what kinds of games it builds (idle and clicker, tycoon and
     crafting, quest and combat RPGs, story adventures). Ask what game they have in mind, or offer to brainstorm
     one together. Go on with mentor §3.
   - **One project:** name it. Recap where it stands and what happened last time, using the Roadmap card. Suggest one next
     step. Go on with mentor §2.
   - **Several projects:** ask which one to work on (name, last edited, current focus), and offer "start a new game"
     as one of the options. Then go on with mentor §2 or §3.
3. **Tools unavailable** (the connector is not connected, or sign-in failed): explain how to connect it (in Claude:
   Customize → Connectors → MultiBit; in Claude Code: `/mcp` → multibit), then offer to start brainstorming a game
   idea in the meantime.

If the user typed something after the command (for example `/multibit:start my potion shop game`), treat it as their
first message: match a project by name, or treat it as a new game idea.
