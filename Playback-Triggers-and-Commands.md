# Playback, Triggers & Commands

Control how, when, and for whom your animations play.

---

## ▸ Playback Modes

| Mode | Behavior |
| :--- | :--- |
| **Play Once (`ONCE`)** | Plays from Frame #1 to the last frame and stops (or closes back depending on after-end settings) |
| **Loop (`LOOP`)** | Repeats continuously from Frame #1 to the last frame |
| **Ping-Pong (`PING_PONG`)** | Plays forward to the last frame, then plays in reverse back to Frame #1 |

You can also configure:
* **Start Delay:** Wait a set number of ticks before starting.
* **Delay After End:** Hold on the final frame before closing or resetting.
* **Closing / Reverse Speed:** Use a separate speed when playing in reverse.
* **Auto-Play on Startup:** Automatically start playing when the server boots.

---

## ▸ Real vs. Client-Side (Packet) Mode

* **Real World Blocks (`REAL`):** Changes actual blocks in the world. Players can walk on them, lighting updates naturally, and everyone sees the same state.
* **Client-Side Packets (`CLIENT_SIDE`):** Sends fake block updates directly to nearby players' clients. Great for decorative loops, per-player visuals, or keeping the real world untouched.

---

## ▸ Player Triggers & Conditions

Open **Conditions** in the Animation Edit GUI to trigger playback automatically when a player matches your rules:
* **Proximity / Range:** Trigger when a player enters a set radius.
* **Sneaking:** Require the player to hold <kbd>Shift</kbd>.
* **Looking At:** Require the player to look at the animation region.
* **Held Item:** Require a specific material or custom item in hand.
* **Permission:** Require a specific permission node.
* **Player Stats:** Check health, hunger, XP level, or potion effects.
* **Auto-Close on Condition Lost:** Automatically reverse/close the animation when no qualifying player remains.

---

## ▸ Sounds, Commands & Frame Rules

Open any frame inside **Manage Frames** to attach per-frame actions:
* **Frame Sound:** Play any Minecraft sound with custom volume and pitch.
* **Frame Commands:** Run console or player commands when a frame plays (or on animation start/stop).
* **Jump / Skip Rules:** Conditionally skip a frame or jump to a different frame index during playback.
