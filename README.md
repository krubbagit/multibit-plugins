# MultiBit plugins for Claude

Make your own browser game by talking to Claude. The **MultiBit** plugin connects Claude to
[MultiBit](https://multibit.games), a browser game engine, and adds a **game design mentor** that coaches you from an
idea to a game you can play.

- **Idle and clicker games:** machines that produce on their own, upgrades and milestone bonuses.
- **Tycoon and crafting economies:** currencies, materials, recipes, shops and research.
- **RPGs:** characters, gear, skills, enemies and turn-based combat, quests and loot.
- **Story adventures:** point-and-click scenes, characters to talk to, narrated stories.

Claude builds the game with you, one small playable piece at a time, adds placeholder art as it builds if you want it, makes voice-overs and sounds when you ask, and gives
you a link to play it in your browser.

## Install

You need a Claude plan that supports plugins and custom connectors. Pick the place you use Claude.

### Claude Code

Type these two commands in Claude Code:

```
/plugin marketplace add krubbagit/multibit-plugins
/plugin install multibit@multibit-plugins
```

Then type `/mcp`, choose **multibit**, and choose to authenticate. Your browser opens the MultiBit sign-in.

### claude.ai and Cowork

1. Open **Customize**, then **Plugins**, then **Add**.
2. Add a marketplace by its git URL: `https://github.com/krubbagit/multibit-plugins`. Or download the zip from this
   repository's [Releases](https://github.com/krubbagit/multibit-plugins/releases) and choose **Upload plugin**.
3. Install **MultiBit**.
4. On the plugin's **Connectors** tab, connect **MultiBit**. Your browser opens the MultiBit sign-in.

A plugin installed on claude.ai also appears in Claude Code at its next start.

## Sign in

1. Sign in to MultiBit with Google or with email. If you have no account, register on the same screen.
2. If the screen says **Verify your email first**, click **Verify my email** and enter the 6-digit code from the email.
3. Read the consent screen: it names the app you are connecting and says it can reach the games you can edit. Click
   **Allow** only if you started the connection yourself.

The sign-in lasts 30 days from the last use, and at most 90 days. After that, connect again.

## Start

Type `/multibit:start`, or just tell Claude what you'd like to make:

- "I want to make a cozy potion-shop game."
- "Start a new MultiBit game from a template."
- "Continue my MultiBit game."

The mentor asks a few questions, builds the first small piece, and gives you two links:

- a **play** link, to try the game in your browser;
- an **Edit Mode** link, which opens the game's in-game editor and updates within seconds while Claude builds, so you
  can watch it change and tweak it yourself.

It keeps a **Roadmap** card in each game (milestones, what you're working on, the last session), so the next chat picks
up where this one stopped. Your game is saved in your MultiBit account, not in the chat.

## Credits and limits

AI work in MultiBit is counted in credits, shared with the AI features inside the MultiBit app. Chat, pictures, voices
and sounds use credits; reading your game does not. The first time there is something to draw, Claude asks whether MultiBit
should make placeholder art and sound for you. With it on, Claude adds placeholder pictures as it builds, and makes
voice-overs and sounds when you ask (or as it builds, if you tell the mentor to). You can change your answer at any time on
**Profile** at https://app.multibit.games/profile, where you also see your credits. Claude tells you once when you are down
to about your last 10%; Game Chat keeps working after credits run out. A new account starts with 25000 credits; a picture
costs 330. Limits include 3 new games per 24 hours, 60 Game Chat turns and 60 generations an hour, and 100000 credits per day.

Building a game takes many tool calls. If Claude asks before each one, choose **Always allow** for the MultiBit tools so a
build runs without interruptions. Claude approves the build assistant's proposals that do what you asked, and checks with
you when it is not sure.

## Disconnect

Open **Profile** at https://app.multibit.games/profile, then **Connected apps**, and click **Disconnect**. Removing the
plugin or connector in Claude also ends the connection.

## Troubleshooting

| You see | What to do |
|---|---|
| Claude says the MultiBit tools aren't available | The connector isn't connected yet. Claude Code: `/mcp`, choose **multibit**, authenticate. claude.ai: the plugin's **Connectors** tab, connect **MultiBit**. |
| The consent screen says the request expired | The request lasts 10 minutes and works once. Start the connection again from Claude. |
| "Verify your email first" | Click **Verify my email** and enter the 6-digit code. |
| Claude lists no games | You're signed in to a different MultiBit account, or you haven't made a game yet. Ask Claude to start one. |
| A limit or credits message | Wait for the time it names, or check your credits on **Profile**. Nothing is charged when a request is refused. |

## Learn more

- Connect Claude, the illustrated guide to this plugin: https://multibit.games/docs/war-table/guides/connect-claude/
- Every tool the plugin can use, credits and limits: https://multibit.games/docs/war-table/guides/connect-an-ai-app/
- The Maker's Atlas, MultiBit's guide for designers: https://multibit.games/docs/
- Your first quest, a 10-minute tour of an example game: https://multibit.games/docs/start-here/your-first-quest/
- Privacy: https://multibit.games/privacy.html

## License

MIT. See [LICENSE](LICENSE). The plugin connects to MultiBit's hosted service at `https://agent.multibit.games`, which is
not part of this repository.
