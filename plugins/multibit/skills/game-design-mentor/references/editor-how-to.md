# Edit Mode how-to (walk the user through doing it themselves)

Use this when the user wants to make a change by hand, or asks "how do I…" about the editor. Give only the steps for
the task at hand, a few at a time, using the exact labels below. Wait for them to say it worked before giving more.
Labels were checked against the editor's code on 2026-11-28. If the user sees something different, believe the user
and adapt.

## The public guides (The Maker's Atlas)

MultiBit's public docs, at https://multibit.games/docs/, have illustrated step-by-step guides built on the example
game Vespera. When the user wants to learn a whole task, or prefers reading to chatting, give them the matching page,
and keep the in-chat steps below short.

| Task | Page |
|---|---|
| First tour: play a little game, then look inside Edit Mode | https://multibit.games/docs/start-here/your-first-quest/ |
| Edit Mode basics (layout, saving, select/move/resize/delete, Undo, ✕ vs From scratch, read-only places) | https://multibit.games/docs/atlas/ideas/edit-mode-basics/ |
| Add components to a scene (drag, move, undo, ✕, From scratch) | https://multibit.games/docs/atlas/guides/add-components-to-a-scene/ |
| New location with scene art | https://multibit.games/docs/atlas/guides/make-a-new-location-with-scene-art/ |
| Link two locations | https://multibit.games/docs/atlas/guides/link-two-locations/ |
| A place's starting items | https://multibit.games/docs/atlas/guides/give-a-place-its-starting-items/ |
| Placing things in a scene (zones, scale) | https://multibit.games/docs/atlas/ideas/placing-things-in-a-scene/ |
| The property window | https://multibit.games/docs/tailors-tent/ideas/the-property-window/ |
| Make a shop | https://multibit.games/docs/forge/guides/make-a-shop/ |
| Make a recipe and craft with it | https://multibit.games/docs/forge/guides/make-a-recipe-and-craft-with-it/ |
| Create a quest | https://multibit.games/docs/forge/guides/create-a-quest/ |
| Build an idle machine | https://multibit.games/docs/forge/guides/build-an-idle-machine/ |
| Move the HUD buttons | https://multibit.games/docs/tailors-tent/guides/move-the-hud-buttons/ |
| Re-colour your game | https://multibit.games/docs/tailors-tent/guides/re-colour-your-game/ |
| Make a one-line story | https://multibit.games/docs/bards-hall/guides/make-a-one-line-story/ |
| Add music and a voice to a story | https://multibit.games/docs/bards-hall/guides/add-music-and-a-voice/ |
| Plan with design cards | https://multibit.games/docs/war-table/guides/plan-with-design-cards/ |
| Component reference (every type) | https://multibit.games/docs/forge/ |

Link a page only when it matches what the user is doing. The Atlas does not yet have its own guide for generating a
place's sound or for placement zones; use the steps below for those. (The basics page is in the built site but goes
live only after the owner deploys BizTycoonWeb.)

## Getting in and around

- **Open Edit Mode** (2D games only): use the `open_game` link (mode edit), or while playing go to the game menu, then **Edit this
  Game**. Editing needs a verified MultiBit account in the game's organization.
- **First edit of a session:** a **Heads up** dialog warns that editing refreshes the current game, so item counts and
  some stats may reset. Choose **Continue**.
- **Layout:**
  - Left: **Add Components** (the palette).
  - Right: **Build Menu**, **Global Shop**, **[Place] Shop**, **Starting Backpack** and sometimes **Add examples**.
    Each is collapsible with ▸/▾.
  - On a narrow window, the palette becomes a bottom sheet and the right panels become icon tabs.
- **Edits save as you go.** There is no Save-all button. The exceptions are the property window's **Save Changes**
  (name, description, image) and each action's own **Save**.
- **Undo / Redo** sit in the top bar and last for this editing session; leaving with ✕ clears them. A few steps can't
  be undone: a shop price, applying a generated sound, and an image that is already generating. A sound saved or applied
  from the Build Assistant's sound widget, or a picture used from its image widget, clears the undo history too (a toast
  says so).

## Add a component to the scene

**One that already exists:**

1. In **Add Components**, find it. **Search components…** matches names and types. Tiles are grouped as
   **Many-add**, **Few-add** and **Single-add**.
2. Press on the tile and **drag it onto the scene**, then release. It is a drag, not a click. Esc cancels.
3. If it has several levels, pick one in **Which level of {name}?**.

Tile badges: **…** means its image is generating, **!** means it has no image yet, and a dimmed tile is already placed.
Greyed tiles are types that can't go in a scene.

**A new one:**

1. Click **＋ Create Component**, then pick what it is (Many-add, Few-add, Single-add or Story).
2. In **New {Type}**, fill in:
   - **Name**
   - **Description Shown Player**
   - **Image**: **Choose image** picks from the media library; **Describe it instead** generates art and uses AI
     credit.
3. Some types ask extra questions:
   - a Recipe asks for **Ingredients** and **What it crafts**;
   - a Quest asks who to **Turn in to**, what **the player needs** and its **Rewards**;
   - a Structure has **This structure can make things**;
   - a Menu button asks **Which menu it opens**.
4. Click **Create**, then drag the new tile from the palette onto the scene.

The player's own character isn't in the palette. Use **Edit the player's character** under the palette header.

## Move, resize, delete

1. **Click** an item to select it. Known quirk: a plain click can sometimes raise the first-edit **Heads up** as if
   the item had moved. Choose **Cancel** if you didn't mean to move it.
2. **Drag** it to move it.
3. Drag the corner grip (**Drag to resize**) to resize.
4. **✕ Delete item** deletes it straight away, with no confirmation. **Undo** brings it back.
5. Right-click an item (or press and hold on touch) for a quick summary: starting count, whether it can be picked up,
   missing image, and so on.
6. The **x{n}** badge on stackable items sets how many start there.

Some items can't be moved:

- An item laid out by a placement zone: drag it out of the zone, or edit the zone.
- An item inherited from another scope.

In a place with a tile grid, dropped and moved items snap to a tile. Hold **Alt** to place one freely.

## Tile grid (isometric city builder)

Players then tap a Build card and a tile to build there. Settle the grid before placing buildings: moving it later moves no items.

1. In the palette click **Tile Grid** (beside **＋ Placement Zone**; a click, not a drag).
2. Tick **Use a tile grid in this place**. Set **Columns**, **Rows** (1 to 40) and **Tile size (pixels wide)**; a tile is half as high as it
   is wide. Changing the tile size resizes every item in the place. **Save**.
3. Drag the grid until it fits the background.
4. **Block tiles**, then tap the tiles nobody can build on (water, roads). Tap again to free one. **Done** when finished.
5. **Settings** opens the dialog again. It also names buildable components that are not unique: those stack up on one tile.

**A picture for things under construction** (one for the whole game): the admin's **Edit User Interface** page, **Construction Picture**, then **Save
Construction Picture**. Or ask Game Chat to set it; through the MCP tools it is `apply_image` with `targetType` `constructionImage`. A building's own sound plays once when a timed build of it finishes.

## Edit a component (property window)

Open it with **✎** on a palette tile, or **✎ Edit** on a selected item.

- **Name, description, image:** click **EDIT** (or the thumbnail), change the fields, then **Save Changes**.
- **Change the picture it has:** ask the Build Assistant ("make the Sword icon rusty"). Its image widget opens
  with your change filled in: check it, choose **Edit picture** (uses AI credit), then **Use this image**.
- **Levels:** the level dropdown at the top. **Add Level** makes an upgrade tier. Higher levels reuse Level 1's
  picture until they get their own.
- **Actions:** **Add action ▾** offers what fits the type. Examples:
  - **Let players harvest this**
  - **Let players sell this**
  - **Let this make something**
  - **Add a craft action**
  - **Let players open this**
  - **Let this play a story.**
  - **Let players upgrade to Level N**
- **Editing an action:** expand the action's row (▸) to change:
  - **Button label**
  - what it takes and **Rewards**
  - in the **Settings** block, **How long it takes** (duration), **Wait before using it again** (cooldown),
    **Pay out the rewards by itself when it finishes** and **Start the next round by itself when it can**
  - **Hide this action from players (draft)**

  Then press that action's **Save**.
- **Who a quest is turned in to:** open the quest (**✎**), pick the level, expand its complete action and set **Turn in
  to**: **Anyone (from the Journal)** or one of the game's NPCs. Save the action; do the same on each level. A note under it
  warns when that NPC is not in any place yet. With an NPC chosen, the Journal shows "Return to …" and the player finishes
  the quest by tapping the NPC.
- **Stats & capabilities**, then **Add a stat or capability…** Only unique items have stats.
- **Buffs & modifiers**, then **Add buffs, modifiers**. The builder shows how the buff **Reads back:** as a sentence.
  An item that raises a stat's maximum (a row such as **+60 Air max**) is made through Game Chat; here it can only be seen and removed.
- **Done** closes the window. **Advanced…** opens the full admin editor.

## New location (Place) and the way there

There is no separate "new location" button. A new Place is made by adding an **Exit** to it:

1. Drag **＋ Exit** from the palette onto the scene, where you want the travel button.
2. In **Add Exit**, give it an **Exit name**. Then choose either:
   - **Existing place**, then pick a **Destination**; or
   - **New place**, then fill in:
     - **New place name**
     - **Choose background**, or **Generate background**, which needs an art style and uses AI credit
     - **Jump to the new place**, on by default
3. Optional: **Requires a resource** locks the exit behind an item (set **Quantity** and **Consume it**).
4. Click **Create Exit**. You can tweak it afterwards in **Exit created** or **Edit Exit**: requirements, effects,
   rewards.
5. **Travel while editing:** select the Exit, click **↗**, then confirm **Travel**. Locks and costs are skipped in
   Edit Mode. Add an Exit in the new place that leads back.

## Shops, building, starting items

- **Sell in a shop:** expand **Global Shop** (sold everywhere) or **[Place] Shop** (sold here), and drag a component
  onto it. After that:
  1. Pick a level if asked.
  2. The property window opens on the new Buy action. Set the price there and press **Save**.

  Currency can't be stocked.
  - **∞** makes the stock unlimited.
  - **x{n}** sets a count.
  - **✕** removes the item from the shop.
- **Let players sell an item:** property window, then **Add action**, then **Let players sell this**.
- **Buildable:** drag a Structure or Container onto **Build Menu**, then set what it costs. If the player cancels a timed build, the
  half-built item disappears and the cost is lost, except what **Back if canceled** (a percent on each used-up cost) returns.
- **What the player starts with:** drag components onto **Starting Backpack**.

## Automatic actions and game mode

- **Make a Structure work by itself:** property window, open its action, **Settings**, tick **Runs by itself whenever it can**
  and **Pay out the rewards by itself when it finishes**, set how long it takes, **Save**. Players get no button for it. In a
  turn-based game 0 turns means once every End Turn.
- **Real-time or turn-based:** the game's settings page in the admin, **Game mode**, then save. You can also set it for them with
  `update_game_details`. Durations are not converted.

## HUD (buttons and counters on the screen edges)

1. Click **HUD** in the top bar.
2. In **Add to the screen**, choose **Buttons** or **Counters**. Drag a tile onto one of the highlighted edge areas.
3. Click an item on the screen to change it:
   - what it **Counts** (the player or this place)
   - **Shows** an icon or a label
   - **At zero:** a counter is hidden in play while there is none to count. **Show 0** keeps it on screen, which suits money the
     player should know about from the start. Or ask Game Chat to "keep the Gold counter visible at 0"
   - **Bars** (progress bars, for example Health)
   - **Size**
   - **Image**
   - **Remove from screen**
4. Drag items to move them between areas.
5. **Look & feel** sets colours, the font, and which menus the player gets.
6. Click **Scene** to go back.

## Background, sound, art style

- **Background** (top bar, or under ⋯): pick an image, then **Confirm Image**. **Generate Image** is there too.
- **Sound** (top bar): opens the place's **Sound** section.
  1. Write a **Sound description**.
  2. Choose a **Kind** (Sound effect or Music) and a **Length**, then **Save sound settings**.
  3. Click **Generate sound**, which costs AI credit and shows the estimate first.
  4. Click **Apply**.
- **A component's own sound** plays once when the player taps it and its details open. Select the component; its **Sound** section
  is below its actions (description and length only: it is always a sound effect).
- **Or ask the Build Assistant** ("a rainy ambience for this place", "a clink when you tap the coins", "a creak when you open the
  door"): it answers with a **sound widget** for that place, component or action: edit the description, length and (for a place) kind and loop, **Save**, **Generate** (AI credit),
  then **Apply**, **Keep** (for a story) or **Discard**; **Pick from library** applies a clip the game already has.
- **"Using placeholder art…" banner:** **Set art style** opens the art style page in the admin area. Set a style
  before generating backgrounds so the art matches.
- **Another look for cut scenes** (for example painted close-ups in a top-down game): the **Style** page's optional **Cut scene art
  style**. Empty means cut scenes use the game's art style. Overlay and Scene effect stories always use the game's.

## Stories

- **See, preview and add a place's stories: 📖 Stories ▾.** In Edit Mode on the **Scene** view, the bar's **📖 Stories ▾**
  lists every story that can play at this place, grouped **On arrival**, **Running in the background**, **Kept here, not
  auto-playing**, **When tapped** and **Given by something here**. Each row has **Edit** (opens the timeline editor in a new
  tab; come back to the game tab and the list updates), **▶ Preview** (plays it here; nothing is saved or given), and on
  arrival rows **Auto-play on/off** and **Remove** (Undo puts it back; the story itself is kept). At the bottom:
  **+ Add existing story…** links a story that already exists, and **+ New story** asks for a name, **When does it play?**
  (When the player arrives — once / Every time they arrive / Loops in the background / When they tap something here / Not
  yet — keep it with this scene) and a type, then **Create & edit** opens the timeline editor. Start here when the user asks
  "what plays here?" or wants a story at this place.
- **A story that repeats on arrival must be a Scene effect** (Loops in the background picks it). A looping full-screen
  Overlay or Cut scene on arrival never ends and locks the place.
- **New story (other route):** **＋ Create Component**, then **Story**. Fill in the dialog lines. Under **When it plays**, choose
  **Place in scene (tap to play, replays)** or **Play when arriving at this Place (once)**.
- **On a character or object:** property window, then **Add action**, then **Let this play a story.** Pick a story, or
  create one by name.
- Full timeline editing (images, keyframes, voice, particles) happens in the admin story editor: **Edit story**, or
  **Open full story editor** after creating one. You can also do it here in chat through the MultiBit tools.
- **How it plays:** **Manage Sequences**, open the sequence, then pick a card under **How does this story play?**:
  **Overlay** (over the live game; a new story starts as one that fills the screen), **Cut scene** (takes over the
  screen on a solid backdrop, blocks taps, never repeats) or **Scene effect** (part of the scene: weather, ambience).
  The panel then shows only that type's options. In chat, ask Game Chat for the type by name.
- **Choices and branches:** in the story editor, select a text beat, open the **Actions** tab and set it to
  **Choose One**. **New story…** adds a choice that leads to a new story, **Travel to…** adds a choice that takes the
  player to a place, and the reward picker adds a choice that gives an item. In chat, ask Game Chat for the choice.
- **Play the next story with no click (auto-continue):** in the story editor, select the last text beat, open the
  **Actions** tab, set it to **Auto-continue to next story** and pick the story (**Set next story**). For nothing on
  screen, use the toolbar button **Add invisible auto-continue at end** instead. Or ask Game Chat ("make part 1 move on
  to part 2 when it ends, with no tap"). The story must not repeat, and it cannot also offer Choose One choices. The
  editor preview never moves on to the next story: try the chain in the game.
- **See the branches:** **Manage Sequences**, then **Story map** (or the **Story map** button in the story editor)
  shows how the game's stories link, where each one plays, and problems such as dead ends and empty stories.

## Testing what you made

- **✕** leaves Edit Mode and continues the current game. The state may be odd after big edits.
- **From scratch** discards this playthrough and starts fresh from the current config. Confirm with **Start fresh**.

## When something is greyed out or refused

- **Read-only place:** the banner says the place shares its layout with other places. The scene can't be edited in
  place (the HUD still can). Suggest the dashboard, or duplicating the place.
- **"This game still uses old travel links…":** older games may block new exits until the old links are cleared in
  admin.
- Toasts explain most refusals, for example "Drop it on the scene, a placement panel, or an open container." Read the
  toast back to the user and help from there.

If the editor can't do what they want, offer to do it through chat (Game Chat proposals). Offer feedback (`feedback.md`)
if the editor confused or blocked them.
