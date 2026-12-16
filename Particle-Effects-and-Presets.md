# Particle Effects & Presets

Add custom 3D particle shapes and animated motion effects to any frame of your animation—or place them permanently anywhere in your world using the Particle Presets Studio.

---

## ▸ Adding Particles to an Animation Frame

1. Enter Editor Mode (`/uba edit <name>`) and open the **Animation Edit GUI**.
2. Open **Frame Particles** and click to get the **Particle Editor Tool**.
3. Use the tool right inside your build:
   * <kbd>Left-Click</kbd> — Place a particle effect at your spot.
   * <kbd>Right-Click</kbd> — Open the Particle Editor GUI for the nearest particle.
   * <kbd>Shift</kbd> + <kbd>Right-Click</kbd> — Open the full list of particles in the current frame.
4. Click **Preview (2s)** inside the Particle Editor anytime to see how the effect looks live in-world.

### Per-Frame Inheritance
When you click **Capture New Frame** (or insert a frame), all particles from your active frame are automatically copied into the new frame. Each frame keeps its own independent copy, so you can move, recolor, resize, or delete particles on one frame without changing earlier frames.

---

## ▸ Particle Customization Options

* **Particle Type:** Choose from Minecraft's full particle registry.
* **42 Patterns (Static & Motion):** Includes Point, Orb, Ring, Sphere, Spiral, Helix, Star, Heart, Halo, Cube, Vortex, DNA, Magic Circle, Tree, Head, Rectangle Pillar, Changing Waves, and more.
* **RGB Color & Dust Size:** Full hex color picker and size control for `DUST` and `DUST_COLOR_TRANSITION` particles.
* **3D Rotation (X / Y / Z):** Tilt and orient any pattern at any angle.
* **X / Y / Z Extends (`0.1x` – `10.0x`):** Stretch or shrink any pattern independently along each axis.
* **Timing & Density:** Adjust particle count, radius, speed, spread offsets, start delay, and duration.

---

## ▸ Particle Presets Studio (`/uba presets`)

Want to reuse a particle setup across multiple animations or place it permanently at spawn?

1. Run `/uba presets` (or click **Particle Presets** in `/uba`).
2. Create or save any configured particle as a named preset.
3. Click **Get Preset Placer Tool** to receive the **Preset Particle Tool**:
   * <kbd>Left-Click</kbd> — Place the preset permanently in the world.
   * <kbd>Right-Click</kbd> — Edit the nearest placed preset.
   * <kbd>Shift</kbd> + <kbd>Left-Click</kbd> — Remove the nearest placed preset.
   * <kbd>Shift</kbd> + <kbd>Right-Click</kbd> — Open the Presets Studio.
   * <kbd>Q</kbd> (Drop) — Vanish the tool cleanly.
