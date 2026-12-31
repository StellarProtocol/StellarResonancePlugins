# CooldownBar

Your skill cooldowns, debuffs and buffs at a glance, so you can see what's coming back without
staring at the hotbar. Show them together on one bar, or float single effects anywhere on screen
as their own tile or bar row.

![Cooldown bar](media/cooldownbar-bar.png)

## How to use

1. Install the plugin and launch the game **Modded**.
2. The bar appears as an overlay. Drag it wherever you want — the position is remembered.
3. Every active effect is a tile: cyan for skill cooldowns, red for debuffs, green for buffs.
   The fill bar and the number show the time left; the small chip shows stacks or charges.
4. Press **F8**, click the gear on the bar, or open CooldownBar from the Stellar menu to open
   **Settings**. It opens centred on the bar.

![Settings](media/cooldownbar-settings.png)

## Settings

Settings has two columns. On the left: **Profile**, **Show automatically** and **Display**. On
the right: **Always show**, the list where you pick single items. Every change is saved at once.

### Show automatically

- **Show all skill cooldowns**, **Show all buffs** and **Show all debuffs** put every active
  effect of that type on the Bar, without picking anything.
- Under each one, **Show hidden items** also shows the effects the game normally keeps out of
  sight. It can only be switched on while its **Show all** is on.

### Always show

- **Skills / Debuffs / Buffs** — switch between the three lists. Each tab shows how many items
  you have picked.
- **Search** the list by name or by ID; the ✕ button empties the box. Each row shows its ID, and
  "+N" means the row stands for that many more IDs with the same name.
- **Hidden** — turn it on to also list the effects the game normally hides (they are tagged
  "hidden"). Picked items are always listed.
- Tick a row to pick it. A picked item always shows on the Bar, even when **Show all** for its
  type is off. Picked items move to the top of the list. Untick it to forget it and its settings.
- Each picked row has a chip that shows where it appears (**Bar**, **Floating**, **Never**).
  Click the chip or the gear to open its **Item settings**.
- Click an item's icon to see its description.

### Item settings

![Item settings](media/cooldownbar-item-settings.png)

- **Show on** — **Bar**: always on the Bar. **Floating**: its own small window that you place
  anywhere (see below). **Never**: never shown, even when **Show all** for its type is on — use
  it to hide one effect you don't care about.
- **When not active** — **Hide**: the item shows only while the skill is on cooldown or the buff /
  debuff is on you. **Keep showing**: it stays in its place all the time. A skill off cooldown
  reads "Ready"; a buff or debuff you don't have shows a dimmed icon and "-". On the Bar, these
  items sit at the front so they don't move around.
- **Floating** (only for Floating items):
  - **Style** — **Tile** (a square tile, like on the Bar) or **Bar row** (the effect's icon,
    name and time left inside a bar).
  - **Size** — **Default** follows **Floating default size**, or choose 75 % to 200 % for this
    item only.
  - **Show name** (Tile) — **Default** follows **Show names on tiles**, or turn the name on or
    off for this tile only.
- **Remove from list** unpicks the item. **Done** closes the window.

### Display

- **Background** sets how solid the bar's panel is. Its colour follows your theme.
- **Hide when empty** (off by default) hides the bar while nothing is active. It comes back with
  the next cooldown or effect, and always shows in the HUD layout editor. While it's hidden,
  open Settings with **F8** or from the Stellar menu.
- **Floating default size** — the size of every Floating item that uses **Default**.
- **Show names on tiles** — writes each effect's name under its tile, on the Bar and on Floating
  tiles.
- Press **?** next to an option for a short explanation.

## Floating items

1. Pick an effect in **Always show**, open its **Item settings** and set **Show on** to
   **Floating**.
2. Choose its **Style**: **Tile** or **Bar row**.
3. Open the HUD layout editor. Every Floating item shows there, so drag each one where you want
   it. For a **Bar row**, drag its edge to set how long it is.
4. Outside the editor, a Floating item shows only while its effect is active, unless you set
   **When not active** to **Keep showing**.
5. You can have up to 50 Floating items. When all 50 are in use, **Floating** can't be chosen
   for another item until you set one back to **Bar**.

![Floating items in the layout editor](media/cooldownbar-floating.png)

## Profiles

- A profile holds all your settings: what shows automatically, your picked items and the
  display options. Make different setups (for example one for raids) and switch between them.
- **New** creates a profile, starting from a copy of the current one or from fresh settings.
  **Rename** and **Delete** work on the profile in the picker. **Default** can't be deleted.
- Each character remembers the profile it used last and switches to it on login. A character
  that has never chosen one uses **Default**.
- Deleting a profile sends the characters that used it back to **Default**.

## Tips

- Settings from an older version are converted automatically and look the same as before.
- Effects that have no picture of their own show a placeholder icon.
- The time left reads in seconds up to 99 s (with tenths under 10 s), then in minutes (e.g. "8m"),
  then in hours. Stacks show up to 99, then "99+".
- Buffs that refresh their timer on a new stack stay visible with an accurate countdown for
  the full refreshed duration.
