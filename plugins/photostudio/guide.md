# Photo Studio

Take beautiful screenshots: hide the interface, move a free camera anywhere around the scene, freeze the moment, pose
anyone, shoot in portrait or square, add looks and lights — then save a high-resolution photo. With **Motion Studio**
you can even make people dance.

![The Photo Studio panel](media/photostudio-inworld.png)

## Quick start

1. Install the plugin and launch the game **Modded**. Photo Studio needs Stellar 2.38.0 or newer.
2. Press **Shift+F10** to open the Photo Studio panel.
3. Press **F10** (or **Capture** at the bottom of the panel) to take a photo. Photos are saved to your screenshots
   folder (Capture → Save to).
4. **Ctrl+F10** hides everything for a clean shot.

All hotkeys can be changed in **Stellar Settings → Hotkeys**. The **Keys** button at the bottom of the panel lists them
with the key each one is set to, plus the free camera's keys.

## The panel

One panel, with seven sections down the left side:

- **Capture** — resolution (1×, 2× or 4× your screen), the photo's **Shape** (Screen, portrait 9:16, 4:5, 2:3, square
  1:1, wide 21:9) with a frame guide, PNG or JPG, photo **Quality**, the folder (**Save to**) and the compact strip for
  the game's own photo mode.
- **Hide** — what to hide on your screen and in your photos.
- **Camera** — the free camera, **Lens** (field of view), **Scene** (freeze, reset, time of day) and **Movement**.
- **Pose** — pose anyone: pose, expression, head and eyes, and where they stand.
- **Lights** — lamps, and a key light and rim for one person.
- **Look** — your saved looks at the top, then colour, depth of field, white balance, LUT, bloom, vignette and film
  grain.
- **ReShade** — ReShade effects and ready-made ReShade presets.

At the top, **Keep look** keeps your look on after you close the panel (depth of field and film grain are photo-only).
The bottom row has the **Capture** button, a line with the photo's size and format, and **Keys**. **Esc** or a click
outside closes the Keys list.

**Quality** (Capture section) raises the game's own render quality: **Supersampling** and **High shadows** can be
**Off**, on while **Composing** (only while Photo Studio is open, so normal play keeps its frame rate) or **Always**.
**Boost shadows for captures** switches to high shadows just for the moment of a photo.

## Hiding things

In the **Hide** section, **Hide now** shows how many things are hidden, and **Show all** brings everything back. Each
item has a **Shown / Hidden** switch, grouped as **People**, **World** and **Effects** — the same items as the game's
own photo screen:

- **Me** and **My own Spirit Echo** hide your character and your Spirit Echo — on your screen only. You can still move
  and fight, and other players still see you.
- **Other adventurers**, **Non-players**, **Enemy**, **Collectible** and **Other Spirit Echo** hide those on your screen.
- **Friends**, **Party** and **Guild** really hide those players, even while other adventurers stay visible. A hidden
  group always wins: a guild mate who is also your friend is hidden when you hide your guild. Party members stay visible
  while you show your party.
- **Game HUD** hides the game's own interface, **Nameplates** the names above characters.
- **Weapon** hides every player's weapon, not only yours.
- **Effects** hides skill, buff and hit effects by who caused them: **Mine** (yours, your pet's and your Battle Imagine's),
  **Party**, **Other players** and **Monsters** (including boss warning areas). Scenery like waterfalls and lamps is never
  hidden. A few effects the game doesn't link to anyone always stay visible.

**Specific people**, right under **People**, hides chosen people. With **Hide these**, open **Pick someone to hide** and
choose from the people near you; they are hidden on top of whatever the switches hide, and ✕ takes someone off the list.
With **Show only these**, open **Pick someone to keep**: everyone else is hidden, including people who arrive later. The
**People** switches dim while it is on, and monsters still follow **Enemy**. Pets and summons follow their owner.
Someone who walks away stays on the list in grey, marked **away**, and is hidden again when they come back. Posing
someone shows them again. Only your screen changes, and photos leave hidden people out. The lists clear when the scene
ends, when you change area, when you press **Show all** or when you close Photo Studio.

These apply while the panel is open and in every photo. **When the free camera starts** picks what is hidden as soon as
the free camera turns on: **Game HUD**, **Nameplates**, **Other players**, **Me** and **Effects** (Effects follows the
Effects switches above). They stay hidden while a scene is set (frozen or people posed), and come back when you reset
the scene or leave the free camera with nothing set. Closing Photo Studio brings everything back. **Ctrl+F10** still
hides everything, including the Stellar overlay.

## Looks

The **Preset** bar at the top of the **Look** section holds your saved looks:

- **‹ ›** step through them, or pick one from the list. The **Next look** hotkey does the same; it has no key until you
  set one in Stellar Settings → Hotkeys.
- **Save** stores your changes in the current look. **Modified** shows that you have unsaved changes, and **Reset all**
  goes back to the saved look.
- **More** has **Save as...**, **Rename...**, **Import...**, **Export** and **Delete...**. Built-in looks can't be
  changed, so use Save as to keep your own copy. Export writes a file you can share; Import reads one from the import
  folder. Deleting a look asks you to confirm first. **Esc** or a click outside closes the More list.
- Picking another look while you have unsaved changes keeps them as **Unsaved look (from …)** at the top of the list.
  A saved look can also keep your lamps and your ReShade preset.

Below the bar, each effect — **Color**, **Depth of field**, **White balance**, **LUT**, **Bloom**, **Vignette** and
**Film grain** — has its own On / Off switch and opens up for its sliders. Depth of field and film grain are marked
**Photo only**. For LUTs, put 256×16 or 1024×32 PNG strips in the LUTs folder (**Open LUTs folder**), then press
**Rescan**.

## ReShade

Photo Studio can use **ReShade** effects — on your screen and in your photos.

1. In the Stellar launcher, open Photo Studio's page and keep **ReShade** ticked under **Dependencies** (on Linux /
   Proton, also keep the **Microsoft shader compiler** ticked). The launcher downloads and checks them before the game
   starts.
2. Launch the game **Modded**. ReShade is only used in Modded launches; **Vanilla** launches stay ReShade-free.
3. Open the **ReShade** section: turn ReShade on with the switch at the top, pick a **Preset** (or **None** for no
   effects), and switch effects on or off under **Effects in this preset**.
4. Under **Download presets**, add ready-made looks with one click — Photo Studio's own and **Community** presets, plus
   links to presets you fetch yourself from the **Author's page** — and under **Shader packs** download the effect packs they use.
   Downloaded presets appear in the Preset list right away.

Fine-tune each effect in ReShade's own menu (**Home** by default). Portrait, square and wide photos leave out effects
that need depth; Photo Studio tells you when that happens.

## Free camera

Press **Alt+F10** (or **Start free camera** in the Camera section) to take control of the camera.

- **Orbit** (default): **right mouse** turns around the person, **mouse wheel** moves closer or further,
  **Q / E** move down / up. **Click** another character to orbit them; **Backspace** returns to you.
- **Fly**: press **Tab** (or pick **Fly** under **Mode**), then **WASD** to move, **right mouse** to look, **Q / E** for
  down / up.
- **Z / C** tilt the camera, **Shift + wheel** zooms (field of view), **R** returns to the game's view.
- **]** zooms in and **[** zooms out (hold to keep going), **\\** resets the field of view. **Camera → Lens** has a
  **Field of view** slider (10–100°) too. The keys are shown on screen.
- **Space** freezes the scene, **H** hides the key hints, **Esc** or **Alt+F10** leaves the free camera.
- **U** (or **Show game UI** in the Camera section) shows the game's interface while the free camera stays on, so you can
  use game windows and their sliders: clicks, drags and the wheel over a game window go to the game. Keys stay with the
  free camera, so open game windows by clicking. Photos never include it, and it turns off when you leave the free
  camera.

**Movement** sets the camera's **Move speed**, **Sensitivity**, **Smoothing**, **Leash radius** and **Invert Y**.

## Freezing the scene

**Space** in the free camera (or **Freeze** in Camera → Scene) pauses the whole game on your screen — everyone, every
skill and effect, and your own character. Leaving the free camera keeps the world paused; press **Unfreeze** or
**Space** again to resume. The game keeps running on the server: a fight goes on, and anything that happened shows when
you unfreeze. A monster killed while frozen stays on screen until you unfreeze.

While frozen, the game's own menus (such as the side panels of its photo mode) open and close normally, and a pose or
**Moment** you pick shows right away.

**Time of day** in the same panel pins the in-world clock to the **Hour** you choose — while **Composing** or
**Always**. Only your game is affected.

## Posing people

In the **Pose** section, choose someone under **Person**: **‹ ›** step through the people near you, or open the list and
search by name. You are at the top, then everyone nearby, nearest first, with their distance; a dot marks people who
already have a pose. In the free camera you can also click a character.

- **Pose** — opens a list of every pose in the game. Search it, filter it with **All**, **Mine** or **NPC**, and star
  (★) the ones you want at the top. Poses you haven't unlocked are marked **not owned** — you can still use them, and
  like every pose they show on your screen only. Drag **Moment** to the exact frame; ▶ / ❚❚ play or hold it.
- **Expression** — step with **‹ ›** or search the list. With **Hold** on it stays until you change it.
- **Head and eyes** — **Default**, **Lens** (look at the camera) or **Free**, and **Lock**.
  In **Free**, drag the dot on the grid to aim, or nudge it with the arrows; **Step** (Fine · Normal · Coarse) sets how
  far each arrow press moves.
- **Place** — move them **side** to side, **forward** and back and up or down (**height**), up to 50 m each way from
  where they stood, and **Turn** them. Use the sliders, or press **Move in world** to drag handles at their feet: the
  point slides them along the ground (**Shift** = up / down), an arrow moves them along one line, and the ring turns
  them (**Ctrl** = 15° steps). Dragging empty space still turns the camera. Moving yourself makes a copy of you, and the
  real you is hidden on your screen only. **Reset place** puts them back where they stood, facing the same way.

**Reset this person** returns their pose, expression, head and eyes, facing and place to normal and keeps them in the
scene. **Remove copy** takes the copy away and shows the real person again.

Other players and NPCs are posed as a copy only you can see; the real person is hidden until you remove the copy or
reset the scene.

![A summoned player moved with the Place handles](media/photostudio-summon-place.png)

### MMD pose files

The **Game / MMD files** switch above the pose list picks where poses come from. **MMD files** lists the .vmd and .vpd
pose files in the poses folder (see **Your files** below); sub-folders become groups. **Open folder** opens it and
**Refresh** reads it again. Pick a file to pose the selected person at once: a one-frame pose is held, and an animated
.vmd plays in a loop, with **Moment** picking the frame. Expression, head and eyes, and Place still work on top. Pose
files work on you and other players, not on NPCs, and they only move the body.

### Summon player

**+ Summon** brings in a player who isn't nearby. Type a name or UID and press **Search**. Names can repeat, so check
the UID, then press **Summon**. Searching by UID works even while the game's name-search cooldown is running. The
summoned player is selected in Pose, and you pose and place them like anyone else. Only you see them, and the real
player is hidden on your screen while their summon is out. In the person list they have their portrait and a
**SUMMONED** tag; ✕ (or **Remove copy**) sends them away. Up to 20 players can be summoned at once.

## Lights

In the **Lights** section:

- **+ Lamp at camera** (or **L** in the free camera) places a lamp where the camera is; **Shift+L** moves the selected
  lamp there. Up to 8 lamps, each with its own On / Off switch. Select one to set its **Colour**, **Strength** and
  **Range**, place it **Around** the selected person (**Height**, **Distance**), **Move here (camera)** or
  **Duplicate** it. **Show lamp markers** shows numbered markers where the lamps are; they are never in the photo.
- **Light people** sets how strongly lamps colour characters (other people near any lamp are coloured too).
- **Person light** gives one person a **Key light** from a chosen **Direction** and a coloured **Rim** on hair, headwear
  and weapons. Pick the person from the same searchable list as in Pose; here a dot marks people who have a key light or
  rim on.

Photos keep the glow of bright light, such as a strong rim light.

## Ending a scene

**Reset scene** (Camera → Scene) unfreezes, removes posed copies and lights, and brings everyone back to normal.
Changing zone, a cutscene or turning Photo Studio off does the same.

## Motion Studio (beta)

Motion Studio makes people dance to MMD motions (.vmd files) — you, copies, players who aren't nearby and even
monsters, all in sync. Open it with the **Motion Studio** tile in the Stellar launcher once you are in the world. Its
hotkeys (play all / stop, pause / resume, show / hide the window) have no key until you set one in Stellar Settings →
Hotkeys.

![Motion Studio with several dancers in sync](media/photostudio-motionstudio.png)

1. **Song** — put each song in its own folder inside the motions folder, just as you downloaded it (**Open folder**
   opens it). Files placed straight in the motions folder are listed as **Loose files**. New files show up on their
   own. **Use this song** gives each dancer a dance, adds the face / lip file and picks the camera and music; you can
   still change any dancer's files afterwards.
2. **Dancers** — you are always on the list; the eye hides you on your screen only. **+ Copy** adds a copy of you.
   **+ Player** opens **Clone player**: find any player by name or UID, even one who isn't nearby, and add them as a
   copy only you see. **+ Monster** opens **Add monster** (experimental: many monsters dance only partly or not at all,
   and green marks the ones that dance well). Up to 20 copies. Each dancer gets a **Dance** file and can take an extra
   face, lip or hands file.
3. **Play** — **Play all** starts everyone in sync. **Pause** holds everyone in their pose, drag the timeline or type a
   time to jump, **Play from here** carries on from that moment and **Stop** ends it. **Loop** repeats the song, and
   **Count-in** gives you a few seconds before it starts.
4. **Save setup** remembers the song's line-up: who dances and where they stand.

- **Place** — the arrows on a copy's card move and turn it, up to 50 m from its spot, with sliders or the same handles
  in the world as Pose › Place. **To me**, **Face me** and **Face camera** are shortcuts; **Done** or **Esc** finishes.
  The camera button does the same for the **Camera base**, the point a camera file moves around.
- **Music** plays the song's .wav or .mp3 with its own **Volume**; only you hear it.
- **Camera** plays the song's camera file and is saved for that song; only you see it. **Hide HUD** hides the game HUD
  and your mods' HUD windows while it plays, and keeps Motion Studio's own windows open.
- **Mouths** move with the song's face / lip file. If something looks off, **More › Motion fixes…** can tilt down arms
  that sink into the body (**Fix arms**), open the mouth wider or shift its timing.

## Your files

Photo Studio keeps its files in the game folder under `stellar\plugindata\stellar.photostudio.data`:

- `motions` — songs and dances for Motion Studio.
- `poses` — MMD pose files for Pose › MMD files.

Files from older versions are moved there automatically the first time.

## Minimizing and closing

- **–** on the panel shrinks it to the small strip and changes nothing.
- **✕** on the panel or the strip, or **Ctrl+Shift+F10**, closes Photo Studio fully: it leaves the free camera,
  unfreezes, resets posed people and lamps, and shows everything you hid. If any of that is running, a small
  **Close Photo Studio?** box lists what will end, with **Cancel** and **Close**.
- In the game's own photo mode, the compact strip has your looks, a few sliders, **Capture** and **Full panel** (turn
  it off in Capture → Game photo mode).
- While Photo Studio is closed, the scene and camera pills show the key that opens it again.
