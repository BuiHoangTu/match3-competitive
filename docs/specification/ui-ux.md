# UI/UX & Theme Specification — Wild Match

Companion to [planning.md](planning.md), [requirement.md](requirement.md), and [system-design.md](system-design.md). Defines the visual direction, core color system, tile identity rules, and surface/typography standards for **Wild Match: Survival in the Wild**.

- **Scope.** Color palette, semantic UI tokens, survival-themed tile iconography (shape + color), HUD/lobby surface treatment, and typography pairing for the Flutter client.
- **Non-scope.** Final vector asset export pipelines, audio engineering, and game-rule mechanics (covered in [system-design.md](system-design.md)).

---

## 1. Visual Direction: Survival in the Wild

Wild Match uses a **tactile wilderness** aesthetic built for fast, low-glare competitive play:

- **Low-glare arena:** Deep forest-slate backdrops reduce eye strain during extended matches and make active board states and power-up telegraphs stand out immediately.
- **Carved & utilitarian chrome:** Crisp `1px` borders and disciplined corner radii (`12px` cards/panels, `8px` buttons/tiles) over heavy drop shadows.
- **Shape + color accessibility:** Per [system-design.md § 1](system-design.md#1-architectural-principles) (`NFR-7`, `NFR-8`), every tile pairs a unique silhouette with a distinct hue so matches remain readable under color-vision deficiency.

---

## 2. Core Color Palette — Campfire & Timber

The UI and arena are anchored by **3 Main** colors and **2 Extra** accent/contrast colors:

| Tier | Name | Hex | Role & Usage |
|---|---|---|---|
| **Main 1** | Deep Pine Slate | `#161C19` | Primary app background, board frame, low-glare match backdrop |
| **Main 2** | Campfire Ember | `#E85D2A` | Primary CTA buttons, active turn highlights, urgent/heat accents |
| **Main 3** | Cedar Moss | `#3D8B5E` | Secondary surface accents, ready/confirmed states, victory indicators |
| **Extra 1** | Signal Amber | `#E5A93B` | Combo/streak highlights, rank badges, turn/timer callouts |
| **Extra 2** | Warm Parchment | `#F4EFE6` | Primary foreground text, high-contrast HUD numerals, crisp icon strokes |

### 2.1 Supporting Surface & Border Tokens

Derived from **Deep Pine Slate (`#161C19`)** for layered Flutter surfaces:

- **Elevated Card Surface:** `#1E2622`
- **Recessed Input / Board Well:** `#0E1310`
- **Subtle Border / Divider:** `#2E3B33`
- **Muted Secondary Text:** `#A3B0A8`

---

## 3. Survival Tile Set (Shape + Color)

Each base tile combines a distinct wilderness silhouette with a high-contrast hue against `#0E1310` / `#161C19`:

| Tile | Silhouette | Primary Hue |
|---|---|---|
| **Campfire Ember** | Flame | `#E85D2A` |
| **River Drop** | Water droplet | `#2B9EB3` |
| **Cedar Leaf** | Layered pine | `#3D8B5E` |
| **Wild Berry** | Twin berries | `#D44D7A` |
| **Flint Stone** | Faceted stone | `#9BA6B5` |
| **Sun Compass** | Compass rose | `#E5A93B` |

---

## 4. Typography & Layout Rules

- **Display & Headings:** Geometric sans-serif (e.g., *Outfit* or *Space Grotesk*, SemiBold–Bold) for screen titles, biome banners, and rank badges.
- **HUD Timers & Counters:** Monospace or tabular-numeral sans (`tabularFigures`) for turn timers and streak counters to prevent horizontal layout jitter.
- **Interactive Targets:** Minimum `44×44` logical px touch targets on mobile boards, with clear focus/selection rings (`#F4EFE6` or `#E5A93B`) for keyboard and pointer parity.
