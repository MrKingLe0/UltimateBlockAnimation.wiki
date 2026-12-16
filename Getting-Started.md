# Getting Started

This guide walks you through installing **UltimateBlockAnimation** and creating your first animated build in under 2 minutes.

---

## ▸ 1. Installation

1. Make sure your server runs **Paper `1.21.11+` / `26.2`** (or a Paper fork) on **Java 21+**.
2. Drop `UltimateBlockAnimation-1.0.0.jar` into your server's `plugins/` folder.
3. Restart your server. The plugin automatically creates `plugins/UltimateBlockAnimation/` with default config and messages files.

---

## ▸ 2. Select a Region

1. Run `/uba wand` to receive the **Region Selection Wand** (a glowing Blaze Rod).
   * Drop the wand (<kbd>Q</kbd>) whenever you're done—it vanishes automatically instead of cluttering the ground.
2. <kbd>Left-Click</kbd> one corner of your build to set **Pos1**.
3. <kbd>Right-Click</kbd> the opposite corner to set **Pos2**.
4. You'll see a glowing cyan particle box outlining your selected area.

> **Tip:** You can also use `/uba pos1` and `/uba pos2` to set corners at your feet, or `/uba deselect` to clear your selection.

---

## ▸ 3. Create & Build Frames

1. Run `/uba create my_gate` (or open `/uba` and click **Create New Animation**).
2. You automatically enter **Editor Mode**, and the **UBA Editor** star appears in hotbar slot 9 (your original slot 9 item is safely saved and restored when you exit).
3. Build **Frame #1**, then press <kbd>Shift</kbd> + <kbd>Right-Click</kbd> with the Editor star to save it.
4. Change your blocks or entities for the next step, open the menu (<kbd>Right-Click</kbd> the Editor star), and click **Capture New Frame**.
5. Repeat for as many frames as you want.

### Editor Star Controls

| Action | What It Does |
| :--- | :--- |
| <kbd>Right-Click</kbd> | Open the Animation Edit GUI |
| <kbd>Shift</kbd> + <kbd>Right-Click</kbd> | Quick-save the current frame |
| <kbd>Left-Click</kbd> (Air) | Switch to the next frame |
| <kbd>Shift</kbd> + <kbd>Left-Click</kbd> (Air) | Switch to the previous frame |

---

## ▸ 4. Play & Exit Editor Mode

1. Open the Animation Edit GUI (<kbd>Right-Click</kbd> the Editor star) and click **Play**, or run `/uba play my_gate`.
2. When you're done editing, run `/uba exit` to leave Editor Mode and restore your normal hotbar item.

> **Note:** While you're in Editor Mode, starting Placement Mode (placing a preset or import) is blocked to avoid conflicts. Run `/uba exit` first before placing a preset.
