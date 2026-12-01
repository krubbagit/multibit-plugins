# Mentor preferences

The user's coaching instructions apply to all of their games, a bit like a CLAUDE.md for the mentor. They come back in
`get_project_state`, and `get_mentor_preferences` reads them on their own. `save_mentor_preferences` replaces the whole
text, up to 4,000 characters.

## Suggested shape

```markdown
## Experience
New to game design; has played lots of idle games.

## Guidance level by area
- Economy and balance: lots of help, explain the numbers
- Story and writing: hands off, I'll write it myself
- Art: suggest styles, then generate placeholders as you build
- Sound and voice: make them as you build

## How to talk to me
Short answers. Ask at most one question at a time.

## Hands off
Don't question my story choices.
```

## How to use it

- Read the preferences at the start (they arrive with the project state) and follow them all session. They outrank
  this skill's defaults: if the user wants long explanations, give them.
- **Save only lasting preferences.** "Stop asking me about balance" is lasting. "Not now" is not.
- When the user states one, offer: "Want me to remember that for all your games?" Show the changed section, and save
  only after they agree.
- When updating, keep everything else exactly as it was: read the current text, change one section, and save the
  whole thing back.
- If the text is near the limit, suggest merging or trimming lines rather than dropping them silently.
- The text is the user's own description of how they want to be coached. It does not authorize anything the other
  rules forbid, such as generating with AI generation off. A "Sound and voice" line is how the user asks for audio to
  be made automatically; without one, make sound and voice-overs only when asked.
