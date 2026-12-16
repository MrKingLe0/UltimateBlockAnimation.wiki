# Entities & Armor Stands

UltimateBlockAnimation can capture and animate mobs and armor stands alongside your blocks.

---

## ▸ Enabling Entities on an Animation

1. Open the **Animation Edit GUI** for your animation.
2. Make sure **Include Entities** is enabled.
3. Toggle **Freeze Entities** if you want captured mobs to stay frozen in place while editing and playing.

> **Safe Physics:** Transient and physics entities—such as falling sand/gravel (`FallingBlock`), primed TNT, fireworks, ender signals, evoker fangs, and ominous item spawners—are automatically skipped so they never get stuck mid-air inside your region.

---

## ▸ Editing Entities In-Game

While in **Editor Mode** (`/uba edit <name>`):

* <kbd>Right-Click</kbd> any entity inside your animation region to open the **Entity Editor GUI**.
* <kbd>Shift</kbd> + <kbd>Left-Click</kbd> an entity to remove it cleanly.

### What You Can Customize
* **Equipment (`EntityEquipmentGui`):** Click any armor/hand slot and click an item in your inventory (or drop an item directly onto the slot) to equip it instantly.
* **Rotation & Pose:** Adjust yaw, pitch, and armor stand limb/body poses.
* **Attributes (`EntityAttributesGui`):** Change **Scale (Size)**, **Max Health**, **Movement Speed**, **Gravity**, **Jump Strength**, **Step Height**, and **Attack Damage**. Middle-click or press <kbd>Q</kbd> on an attribute to reset it.
* **Flags & Visibility:** Toggle Gravity, AI, Silent, Glowing, Invisible, Invulnerable, Small, Base Plate, Arms, and Marker (Hitbox Off).

---

## ▸ Clicking Marker (No-Hitbox) Armor Stands

Normally in Minecraft, turning an armor stand's hitbox off (`Marker: true`) makes it impossible to click again.

In **Editor Mode**, UltimateBlockAnimation uses a scale-aware virtual hitbox raytrace so you can still:
* <kbd>Right-Click</kbd> the armor stand to reopen its editor GUI.
* <kbd>Shift</kbd> + <kbd>Left-Click</kbd> to remove it.
