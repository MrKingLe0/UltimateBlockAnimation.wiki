# Commands & Permissions

Main command: `/uba`  
Aliases: `/ubanim`, `/blockanim`

---

## ▸ Commands

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/uba` or `/uba menu` | Open the main animations GUI | `uba.menu` |
| `/uba gui <name>` | Open a specific animation's edit GUI | `uba.gui` |
| `/uba wand` | Give yourself the region selection wand (<kbd>Q</kbd> to remove) | `uba.edit` |
| `/uba pos1` | Set Pos1 at your current block location | `uba.edit` |
| `/uba pos2` | Set Pos2 at your current block location | `uba.edit` |
| `/uba deselect` | Clear your current region selection (`unsel`, `clear`) | `uba.edit` |
| `/uba create <name>` | Create a new animation from your selected region | `uba.edit` |
| `/uba delete <name>` | Delete an animation (restores backup blocks if placed from preset/import) | `uba.edit` |
| `/uba edit <name>` | Enter Editor Mode for an animation | `uba.edit` |
| `/uba exit` | Exit Editor Mode (`done`) | `uba.edit` |
| `/uba frame add <name>` | Capture a new frame at the end | `uba.edit` |
| `/uba frame save <name> <index>` | Overwrite an existing frame | `uba.edit` |
| `/uba frame load <name> <index>` | Load a frame into the world | `uba.edit` |
| `/uba frame insert <name> [index]` | Insert a captured frame at a position | `uba.edit` |
| `/uba frame duplicate <name> <index>` | Duplicate a frame | `uba.edit` |
| `/uba frame delete <name> <index>` | Delete a frame | `uba.edit` |
| `/uba play <name> [once\|loop\|ping_pong]` | Play an animation | `uba.play` |
| `/uba pause <name>` | Pause playback | `uba.play` |
| `/uba resume <name>` | Resume paused playback | `uba.play` |
| `/uba rewind <name>` | Rewind back to Frame #1 | `uba.play` |
| `/uba stop <name>` | Stop playback | `uba.play` |
| `/uba animpresets` | Open the saved Animation Presets menu | `uba.edit` |
| `/uba savepreset <name>` | Save an animation as a reusable preset | `uba.edit` |
| `/uba presets` | Open the Particle Presets Studio | `uba.edit` |
| `/uba export <name>` | Export an animation to `exports/<name>.ubapack` | `uba.edit` |
| `/uba import [file] [newName] [here\|pos1\|original]` | Open the import menu or start placing a `.ubapack` | `uba.edit` |
| `/uba place <left\|right\|front\|back\|up\|down\|rename\|confirm\|cancel>` | Control an active placement session (used by the chat buttons) | `uba.edit` |
| `/uba list` | List all loaded animations | `uba.menu` |
| `/uba info <name>` | Show details about an animation | `uba.menu` |
| `/uba reload` | Reload `config.yml`, `messages.yml`, and particle presets | `uba.reload` |
| `/uba help [page]` | View in-game command help | — |

---

## ▸ Permissions

| Permission | Description | Default |
| :--- | :--- | :--- |
| `uba.admin` | Full access to all commands, tools, and GUIs (includes all nodes below) | OP |
| `uba.menu` | Access `/uba menu`, `/uba list`, and `/uba info` | OP |
| `uba.gui` | Access `/uba gui <name>` | OP |
| `uba.edit` | Create, edit, delete, import, export, and manage presets | OP |
| `uba.play` | Play, pause, resume, rewind, and stop animations | OP |
| `uba.reload` | Reload plugin config and messages | OP |
