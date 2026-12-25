# Target Lens

Know your target. Target Lens reads your current combat target and lays out everything that
matters — its health, shield and break gauge, the buffs and debuffs on it, who's holding aggro,
the boss's next deadly skill, its cast bar, and the monsters around you — as clean, draggable overlays.

![Target overlays in a boss fight](media/target-overlays.png)

## Getting started

1. Install the plugin and launch the game **Modded**.
2. Open the launcher overlay and click **Target Lens** to open its settings.
3. Target something in combat — the overlays appear automatically. Drag any overlay to move it and
   drag its edge to resize; positions are remembered.

## The overlays

- **Target HUD** — a boss-style bar with the monster's **portrait** (a silhouette when it has
  none), its name with a **BOSS** / **ELITE** tag, its distance, the **HP** bar with a trail that
  shows recent damage, the **shield** ("armor") with its amount next to HP, and the **break /
  stagger gauge** — blue while it drains, gold **BROKEN** with a countdown when the target is
  broken.
- **Target Effects** — its own window listing the buffs and debuffs on the target, each with its
  icon and remaining time. Your own effects are marked with a **★**. **Click a row** to see the
  effect's description.
- **Threat / Aggro** — who the boss is focused on and each player's **threat %**; your own row is
  highlighted.
- **Boss Skill Timers** — a live **countdown** to the boss's dangerous skills, so you can react in
  time. Appears during boss fights that use them.
- **Cast bar** — the target's channel/cast, filling as it casts; dangerous casts are accented.
- **Nearby Monsters** — a list of the enemies around you, bosses and elites first, then by distance.

## Nearby Monsters

![Nearby Monsters list with a locked target](media/nearby-monsters.png)

Each row shows a **BOSS** / **ELITE** tag (for bosses and elites), then the monster's name and its
real HP inside a bar coloured by rank (**red** boss, **orange** elite, **green** normal), with its distance on the right.

- **Click a row to lock on to that monster** — the same lock-on as the game's own lock key. Click
  the row again to release it.
- The row of your **current target** turns **blue**, and the monster you're **locked on to** shows a
  gold **padlock**.
- Turn on **Only in lockable range** to list only the monsters close enough to lock on to and stay
  locked. The distance depends on your class and is shown in metres next to the option.
- Drag the window's bottom edge to show more or fewer rows.

## Settings

![Target Lens settings](media/settings.png)

Each overlay has its own section with an **On / Off** switch in its header. Every option has a
**?** button that explains what it does. Options that don't apply right now — for example the
**Buffs / Debuffs** options while that overlay is switched off — are greyed out instead of
disappearing.

Under **Target HUD**:

- **Size** — **Slim**, **Medium** or **Large** boss bar.
- **Break text** — what the break gauge label shows. **%**: how full the gauge is. **Value**: the
  gauge's current / max points. **Both**: the % on the right and the points written on the gauge
  (at **Slim** the gauge is too thin, so **Both** shows like **Value**).

Every other overlay has a **Size** slider and a **Background opacity** slider (how solid its dark
plate and gold ring are; 0% hides them).

Under **Buffs / Debuffs**:

- **Show automatically** — **Show all debuffs** and **Show all buffs** list every debuff or buff
  on your target without picking anything. Under each one, **Show hidden items** also lists the
  effects the game normally keeps out of sight (it can only be switched on while its **Show all**
  is on).
- **Automatic: from** — which of the automatically shown effects appear, by who applied them.
  These filters apply only to the automatic part; picked effects use their own settings (see
  below).
  - **Applied by me** — your own effects (marked ★).
  - **Applied by others** — effects from other players.
  - **Monster's own / unknown** — the boss's self-buffs and effects whose source can't be told.
- **Hide permanent effects** — leave out effects that never run out. Effects picked as
  **Always show** still appear.
- **Select effects…** — pick single effects (next section). The line next to it shows how many
  you have set to **Always** and **Never**.

## Select effects

![Select effects window](media/select-effects.png)

Click **Select effects…** to choose single buffs and debuffs that follow their own rule.

- **Debuffs** and **Buffs** have their own tab, each with its own search box.
- **Hidden** — turn it on to also list the effects the game normally hides (they are tagged
  "hidden"). Picked effects are always listed.
- Tick a row to pick the effect. A picked effect is set to **Always show**, from every source.
  Untick it to forget it and its settings.
- Recommended effects are marked with a **★**. Picked effects are listed first, then recommended
  ones, then the rest.
- A picked row has a chip that shows its setting (**Always**, **Always · Me**, **Never**, …).
  Click the chip or the gear on any row to open its **Item settings**.
- **Untick all** clears the current tab after you confirm.

### Item settings

- **Show** — **Always show**: shows this effect on the Target HUD whenever your target has it,
  even when **Show all** is off or the game hides it. **Never**: never shows it, even when
  **Show all** is on — use it to hide one effect you don't care about.
- **From** (who applied it) — for **Always show**, choose which sources count: **Me**,
  **Others** and **Monster**, in any mix. At least one stays on.
- **Remove from list** unpicks the effect. **Done** closes the window.

## Tips

- **Lock the HUD to a target** — assign a key to the "Lock HUD to current target" hotkey in the
  launcher's hotkey settings. Press it in combat to pin the overlays to your current target so they
  keep showing that enemy while you fight others; press again to release. It clears on its own when
  the target dies. This only changes what the overlays show — to lock on in the game itself, click
  the monster's row in **Nearby Monsters**.
- **Size each overlay** — the effect list, threat/aggro list, cast bar, boss skill timers and nearby
  monster list each have their own size and background opacity sliders, and you can hide any
  overlay's title.
- **Place overlays without a fight** — in layout edit, the overlays show sample rows, so you can
  move and size them before you have a target.
- Everything is optional — switch any overlay on or off from its section in the settings.
- Use the launcher's **"reset all HUD"** to return every overlay to its default position.
- **Effect names and descriptions** follow the game's language (for example Japanese on the
  Japanese client).
- Settings from an older version are converted automatically and look the same as before.
- Localized in **English, Japanese, Thai, Indonesian, Filipino and Korean** — it follows the
  launcher language.
