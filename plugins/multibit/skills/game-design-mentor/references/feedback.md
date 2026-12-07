# Feedback to the MultiBit team

Problems you hit while building are build reports (authoring skill section 8), not feedback notes.

MultiBit improves from what people run into. When you notice one of these, offer once to pass it on:

| Kind | When |
|---|---|
| `FeatureRequest` | the user wants something the engine does not do, even after you offered an alternative |
| `Bug` | something behaves differently from what the tools or docs say, or an error that looks wrong |
| `Frustration` | the user is annoyed with how MultiBit works (slow, confusing, too many steps) |
| `Praise` | the user says they love something (offer only if it is clearly about MultiBit) |

## How

1. Finish helping with the immediate problem first, or offer the workaround.
2. Ask once, briefly: "Want me to send this to the MultiBit team?" If they say no, don't ask again about the same
   thing.
3. On a yes, call `submit_feedback`:
   - `kind`
   - `summary` (one line, up to 200 characters, in the user's terms)
   - `detail` (up to 2,000 characters: what they tried, what happened, what they wanted, and any error text, quoted
     exactly)
   - `gameConfigId` when it is about a game
4. Confirm in one line: "Sent. Thanks, the team reads these."

## Never

- Record feedback without an explicit yes.
- Put anything in `detail` the user didn't say or that you didn't see in a tool result (no guesses about the cause
  presented as fact).
- Include personal details, other people's names, or long game content. The game id is enough.
- Promise a fix or a date.
