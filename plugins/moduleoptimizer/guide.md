# Module Optimizer

Finds the best set of 5 modules from your inventory for the attributes you want, and can equip it
for you through the game's own equip flow.

![Setup and Results side by side](media/module-optimizer.png)

## How to use

1. Install the plugin and launch the game **Modded**.
2. Log in to a character, open the Stellar menu and click **Module Optimizer**. The **Module
   Optimizer** (setup) window opens, and the **Optimizer Results** window opens beside it.
3. Under **Categories**, pick the module types to use: **Attack**, **Assist** and/or **Defend**.
4. Under **Targets**, press **+ Add attribute** and pick the attributes you want. Each target has
   an optional **min** box: the lowest total that attribute must reach (e.g. *Elite Strike 20*).
5. Under **Results**, set how many **Combos to show**, then press **Optimize**.
6. The best sets appear in **Optimizer Results**, compared with your **Equipped now** set. Each
   card shows its score, how much better it is than what you wear, your targets, and under
   **Also** the set's other strong attributes.

![Details of a result](media/moduleoptimizer-results.png)

7. Press **Details** on a card to see its 5 modules, slot by slot, and a **Now / New / Change**
   table for every attribute that changes.
8. Press **Apply**, then **Confirm** within a few seconds. The window shows which slots will
   change before anything is equipped.

![A target without a minimum](media/moduleoptimizer-targets.png)

## Tips

- **A minimum is what makes an attribute required.** Results are ranked by overall score, so a
  target with an empty **min** box won't change the result. The setup window tells you so, and
  the results note it too. Set a minimum when you need the attribute.
- The search runs in the background with a progress display, so the game keeps running while it
  works. Press **Cancel** to stop it.
- Modules you get while playing count right away; there's no need to relog (needs Stellar
  framework 2.41.0).
- If "No combination reaches all your minimums" appears, lower a minimum or turn on more
  categories.
- Apply goes through the game's own equip flow and never bypasses its checks. It is verified:
  after the change, the equipped set is re-checked and any slot the server ignored is equipped
  again once. If a slot still didn't stick, the window names it so you can press **Apply** again.
- If your modules change somewhere else while Apply is running, it stops and asks whether to
  continue.
