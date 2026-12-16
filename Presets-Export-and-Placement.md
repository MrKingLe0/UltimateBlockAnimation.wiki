# Presets, Export & Interactive Placement

Reuse your best animations anywhere on your server or share them across servers with `.ubapack` files.

---

## ▸ Saving Reusable Animation Presets

1. Open your animation in `/uba` and click **Save as Preset** (or run `/uba savepreset <name>`).
2. Presets are stored in `plugins/UltimateBlockAnimation/presets/`.
3. Run `/uba animpresets` anytime to browse, place, or delete (`Shift + Right-Click`) your presets.

---

## ▸ Exporting & Importing `.ubapack` Files

1. Run `/uba export <name>` (or click **Export** in the Animation Edit GUI).
2. This creates a single portable file in `plugins/UltimateBlockAnimation/exports/<name>.ubapack`.
3. To move it to another server, copy that `.ubapack` file into the other server's `plugins/UltimateBlockAnimation/imports/` folder.
4. Run `/uba import` in-game to browse and place it.

---

## ▸ Interactive Placement Controller

When you click a preset or import to place it:
* You see a **live ghost-block preview** and a **glowing particle bounding box**.
* Your live `X / Y / Z` coordinates and size appear continuously on your **actionbar**.
* A one-time **Placement Controller** appears in chat with clickable buttons:
  * `[◀ Left]` `[Right ▶]` `[▲ Front]` `[▼ Back]` `[⬆ Up]` `[⬇ Down]` — Nudge the build 1 block relative to the direction you're facing.
  * `[✔ Confirm Place]` — Finalize and register the animation at that exact spot.
  * `[✎ Rename]` — Give the placed animation a custom name before confirming.
  * `[✖ Cancel]` — Cancel placement and clear the ghost preview.

### Automatic Terrain Restore
Right before confirming a preset or `.ubapack` placement, the plugin automatically saves a snapshot of the original blocks in that region (`backup.uba`). If you ever delete that animation later, the original blocks are restored cleanly.

> **Safety Guards:** Placement Mode is blocked while you're in Editor Mode (exit with `/uba exit` first). While placing, plugin tools and conflicting `/uba` commands are paused, and changing worlds cancels the placement cleanly so no ghost blocks are left behind.
