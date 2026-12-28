# MultiTool

A handful of small quality-of-life tools in one window: mute other players' instruments, auto-accept
invites from the people you choose, unlock every language this game client ships, show NPC dialog
instantly, hide other players' effects for smoother fights, turn on a screensaver while you're away, and tidy up a few of the game's own screens. The Dungeon tool also gets you through dungeons faster.

![The MultiTool hub](media/hub.png)

## Getting started

1. Install the plugin and launch the game **Modded**.
2. Log in to a character, open the Stellar menu and click **MultiTool**.
3. Click a tool card to open it. Each card shows what that tool is doing right now.
4. MultiTool shows its windows in the language chosen in Stellar's settings. Switching the language there updates it straight away.

## Mute Instruments

Silence the instruments of other players who are performing nearby. Only their notes go quiet: the
performer, their animation and their nameplate stay exactly as they are.

![Mute Instruments](media/band-mute.png)

- **Enable** turns muting on or off.
- **Mode** picks how the list works:
  - **Blacklist**: the players on your list are muted, everyone else plays as normal.
  - **Whitelist**: everyone is muted except the players on your list.
- **Hearing now** lists everyone you can hear playing right now. Click a name to add it to your list.
- **Muted** / **Allowed** is your saved list. Click a name to take it off again.
  **Unmute all** (or **Clear allow-list**) empties it.

Your list is kept between sessions, so a player you muted stays muted the next time they play near you.

## Auto-Accept Invites

Accept invites and requests automatically. Each kind has three choices: **Off** (you answer it yourself), **Listed** (only from players on your list) and **Everyone**.

![Auto-Accept Invites](media/auto-accept.png)

- **Party**: party invites, and requests to join your party.
- **Social**: co-op emotes and ride-together invites.
- **Party leader requests**: a party member asks to take over as leader while you lead.
- Each player on the list has their own **Party**, **Social** and **Leader** switches, used when that kind is set to **Listed**. Remove a player with the **✕** on their row, or empty the list with **Clear all**.
- Once something is accepted, the game's invite card closes by itself.

### Adding a player

![Add Player](media/add-player.png)

- **From the name card**: open any player's name card (click their name or avatar) and press
  **Auto-Accept** in the card's button row. They're added to your list and a small window opens where
  you pick what to accept from them. Every switch starts off.
- **By name or UID**: click **Add player…**, type part of a name or a UID and press **Search**. Names can repeat, so check the UID before you press **Add**. The game limits how often you can search, so wait a few seconds between searches.

## Language & Text

Show every text and voice language this game client contains in the game's
**Settings › Language**, not just the ones offered in your region, and make NPC conversation text appear
instantly.

![Language & Text](media/language-text.png)

- **Unlock all text languages** adds every text language to the game's language list.
- **Unlock extra voice languages** adds the voice languages your client has.
- Language changes take effect after you restart the game. Then pick the language in the game's own settings.
- **No text animation** (under **NPC dialog**): NPC conversation lines appear in full right away instead
  of letter by letter. It works from the next line, no restart needed. Off by default.

## Performance

Smoother fights in crowded dungeons and raids. Hide other players' skill effects, and redraw the
party list less often.

![Performance](media/performance.png)

**Hide** (a switch that is On hides that kind of effect):

- **Other players' effects**: hides the skill effects other players cast. It goes by who cast the
  skill, so a boss attack that lands on another player still shows. Three rows fine-tune it:
  - **…their pets & summons**: also hide their pets, summons and the projectiles they fire.
  - **…their heals & buffs**: also hide their healing circles and support zones. Leave this Off to
    keep seeing where to stand.
  - **…their effects on me**: also hide heals, shields and other effects they put on you.
- **My own effects**: hides your own skill visuals.
- **Boss & monster effects**: hides the boss's and monsters' own skill visuals.
- **Telegraphs & important markers**: boss attack warnings, danger zones and aiming circles.
  ⚠️ Turning this On hides boss warnings, which can make raids unplayable. Leave it Off.

Raid and dungeon ground marks always stay visible. Hidden effects are also silent.

**Party list**: **Reduce party list updates** redraws the party list's HP bars and buff icons at most
**10** or **5** times per second. This helps most in raids. HP bars may lag up to 0.1 s (or 0.2 s at
5 / sec), and buff icons still show.

**Where** picks whether both features work **Everywhere** or only in **Dungeons & raids** (the
default). Everything starts Off, so turn on what you want.

## Power Saving

Turn on the game's screensaver while you're away. It lowers the frame rate and covers the screen.

![Power Saving](media/power-saving.png)

- **Enter power saving** starts it right away.
- Your hotkey turns it on and off: **End** by default, changeable in **Settings › Hotkeys**.
- To leave, press the **Exit** button on the screensaver or your hotkey. It also ends when you log out.

## Game UI Tweaks

Small fixes for the game's own screens. Each one has its own switch, and both are **Off** by default.

![Game UI Tweaks](media/game-ui-tweaks.png)

- **Monthly card reward › Close it automatically**: the monthly card's daily reward is already given
  when you log in. This closes the reward popup for you and marks it as seen, so it doesn't come back.
- **Wardrobe › Merge clothes and accessory tabs**: the Wardrobe shows the clothes slots and the accessory
  slots side by side in one tab, so you don't have to switch tabs. Accessory slots still zoom in on the
  head like before, and your character stays centred in the space that's left. The weapon skin tab is
  unchanged. This applies the next time you open the Wardrobe.

![Wardrobe with merged tabs](media/wardrobe-merge.png)

## Dungeon

Get through dungeons faster. Each feature has its own switch and is **Off** by default.

![Dungeon](media/dungeon.png)

- **Show Leave button immediately**: the result screen's button reads Leave right away instead of waiting
  for the vote. In Tag at Starland it skips the team results and goes straight to your own.
- **Auto leave dungeon**: leaves for you after the time you set with **Leave after** (0–10 seconds, 0 = instantly).
  It only works while **Show Leave button immediately** is on.
- **Skip start countdown screen**: hides the full-screen countdown and shows a small one on your HUD.
- **Skip cutscenes**: boss intros, boss deaths and story cutscenes don't play. The victory pose stays.
- **Show cutscene countdown on HUD**: shows how long other players are still watching the cutscene you skipped.

The leave options don't change the screens shown after a defeat, or in Tower Defend, World Boss and Trial Road.

Contributed by **EGYN**.

## Notes

- MultiTool opens only while you're in the world, and its windows close when you log out.
- Muting only affects what you hear. Other players still hear each other as normal.
