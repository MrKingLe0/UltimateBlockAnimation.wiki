# Configuration & FAQ

---

## ▸ `config.yml`

```yaml
settings:
  # Maximum total blocks allowed in a single animation region (safety limit)
  max-region-volume: 32768

  # Default delay in ticks between frames for newly created animations (20 ticks = 1 second)
  default-frame-delay-ticks: 10

  # Default client-side packet render distance in blocks
  default-view-distance: 64

  # Ticks to wait after server startup before starting auto-play animations
  auto-play-startup-delay-ticks: 40

  # Particle outline refresh interval in ticks while editing or selecting a region
  particle-outline-interval-ticks: 10

  # Spacing between outline particles in blocks (higher = fewer particles)
  particle-step: 0.75
```

---

## ▸ Customizing `messages.yml`

Every chat message and actionbar line is stored in `plugins/UltimateBlockAnimation/messages.yml`.
* Supports standard `&` color codes (e.g. `&a`, `&e`, `&d`).
* Supports hex colors (`&#9B5DE5`) and legacy gradients (`&x&r&r&g&g&b&b`).
* Run `/uba reload` to apply changes without restarting.

---

## ▸ Plugin Folder Layout

```text
plugins/UltimateBlockAnimation/
├── config.yml
├── messages.yml
├── particle-presets.yml
├── animations/
│   └── <animation_name>/     # Binary animation frames + backup.uba
├── presets/                  # Reusable animation presets (.ubapack)
├── exports/                  # Exported .ubapack files
└── imports/                  # Drop .ubapack files here to import
```

---

## ▸ FAQ

**Will this lag my server?**
No. Animations use indexed block palettes, skip unchanged blocks between frames, respect view distances, and save asynchronously off the main thread. For large decorative loops, switch the animation to **Client-Side Packet Mode**.

**Does it work on Spigot or Folia?**
No. It is built for **Paper `1.21.11+` / `26.2`** (and Paper forks like Purpur) on **Java 21+**.

**Why can't I place a preset while editing an animation?**
To prevent tool and preview conflicts, Editor Mode and Placement Mode cannot run at the same time. Run `/uba exit` first, then place your preset.

**What happens if I drop the Region Wand?**
Dropping (<kbd>Q</kbd>) the Region Selection Wand or Preset Particle Tool deletes it cleanly instead of dropping an item on the ground. Run `/uba wand` anytime to get a fresh one.
