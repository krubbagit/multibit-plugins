# Helping the user follow along in the in-game editor

MultiBit games are edited inside the running game, in **Edit Mode**. Seeing their game change as you work builds the
user's confidence, and so does making small tweaks themselves. Encourage both, and don't make the user feel they must
do everything through chat.

## The link

`open_game` gives a one-click link. It works once and expires after 10 minutes, so ask for a new one rather than
reusing an old link. For a 3D game only mode `media` gives a link: Edit Mode and the MultiBit player do not draw 3D.

- **mode `edit` (default):** opens the game in Edit Mode at the player's current location. It **follows changes made
  in this chat within seconds**, so the user can keep the tab open beside the chat and watch components appear, art
  arrive and placements change.
- **mode `play`:** a playtest. A running playtest does **not** pick up later changes, so the user has to reopen it to
  see them.

At the start of a building session, offer the edit link once:

> "Want to watch as we build? Open this link and keep the tab next to the chat. It opens your game in Edit Mode and
> updates within a few seconds after each change."

## What to tell the user (only what they need, when they need it)

**Edit Mode bar (top right):**

- **✕ Exit edit mode:** goes back to playing, **continuing the current game**. The game state can be odd after big
  edits (an item they already used, a quest half done), because the save was made before the change.
- **From scratch:** throws the current playthrough away and starts a fresh game from the beginning (confirm with
  **Start fresh**). Use it to test the opening, or whenever the state looks wrong. On a narrow window it sits under the
  **⋯** menu.
- The **first edit** of each session shows a **Heads up** confirmation that editing refreshes the current game. That's
  normal; choose **Continue**.
- Leaving with ✕ clears Undo history.

For step-by-step help with doing things by hand (adding components, new locations, shops, HUD, stories), use
`editor-how-to.md`.
- **– Minimize:** tucks the editor away. **✎ Edit** brings it back.
- **Scene / HUD:** switches between editing this place and its items, and editing the buttons and counters around the
  screen edges.
- **Undo / Redo:** undo their own edits made in the editor.
- **📖 Stories ▾** (Scene view): every story that plays at this place; preview, edit, add or make a new one there.

**Getting back into Edit Mode while playing:** open the game menu, then choose **Edit this Game**.

## Suggested rhythm for a slice

1. Before building, if the edit tab isn't open, offer the edit link.
2. After the proposal is applied: "It's in. You should see the herb patch on the Village Green now."
3. Ask them to try it: "Press ✕ to play from where you are, or **From scratch** to try it as a new player would."
4. When they come back, ask how it felt. Remind them that menu → **Edit this Game** returns to the editor.

Prefer **From scratch** when testing the start of the game or a fix to the opening. Prefer **✕** when testing
something late, so they don't have to replay everything.

## The user editing themselves

- Invite small hands-on tweaks: moving an item, resizing it, changing a name or a price. "You can drag it where you
  like in Edit Mode; I'll work with wherever you put it."
- Respect preferences. If the user wants to do more themselves, guide them step by step rather than doing it for
  them.
- **After the user edits on their own, re-read before you change anything:** use `get_project_state` or
  `query_game_config`. Never assume the config is as you left it. Placement you set may have moved.
- If they get stuck in the editor (can't find a button, an edit didn't take), help them, and offer feedback to the
  MultiBit team when something seems confusing or broken (`feedback.md`).

## Don't

- Don't push the editor on someone who only wants to chat about design.
- Don't paste a new link every turn. One per session, plus a fresh one if they ask or the old one expired.
- Don't describe editor controls you haven't seen in this list or in the engine docs (`search_config_docs`, UI
  corpus). If unsure, say what the user should look for rather than inventing a button.
