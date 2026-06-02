# Lil Lub-Dub — Biology Games

Interactive HTML5 games built for a non-profit youth-led organization dedicated to making biology fun, interactive, and accessible for middle and high school students. 

Each game is a **single self-contained HTML file** — no build step, no dependencies, no server required. They load directly in any browser and can be embedded anywhere via `<iframe>`.

---

## Games

### 1. Immune Defense Recruiter
**File:** `game1-defense-force-recruiter.html`

A drag-and-drop matching game where players deploy immune cells and organs to their correct "command bases." Each correct placement reveals a fun fact about that cell or organ.

- 8 units: B-Cells, T-Cells, Macrophages, NK Cells, Thymus, Spleen, Bone Marrow, Lymph Nodes
- Drag & drop + click-to-select fallback (works on touch)
- Shuffle on every restart
- End screen with accuracy rating

---

### 2. Build a Cell
**File:** `game2-build-a-cell.html`

Players drag organelles from a shelf into their correct positions inside a living cell. Two difficulty levels selectable before each game.

- 8 organelles: Nucleus, Mitochondria, Endoplasmic Reticulum, Golgi Apparatus, Ribosome, Lysosome, Vacuole, Centrosome
- **Easy** — ghost shape outlines guide placement
- **Hard** — name labels only, no shape hints
- Organelle-specific idle animations after placement (glow, pulse, spin, bounce)
- Cell "comes alive" when fully assembled

---

## Embedding on a Website

Each game is designed to be embedded via `<iframe>`. Paste this wherever you want a game to appear:

```html
<!-- Game 1: Immune Defense Recruiter -->
<iframe
  src="https://YOUR_USERNAME.github.io/lillubdub-games/game1-defense-force-recruiter.html"
  width="100%"
  height="680px"
  frameborder="0"
  style="border-radius: 12px; border: none;"
  allowfullscreen>
</iframe>
```

```html
<!-- Game 2: Build a Cell -->
<iframe
  src="https://YOUR_USERNAME.github.io/lillubdub-games/game2-build-a-cell.html"
  width="100%"
  height="700px"
  frameborder="0"
  style="border-radius: 12px; border: none;"
  allowfullscreen>
</iframe>
```

**Recommended dimensions:**
- Minimum width: `560px` (games reflow at `680px` and below)
- Height: `650–750px` for comfortable play without scrolling

---

## Tech Stack

- Pure HTML5, CSS3, vanilla JavaScript
- No frameworks, no build tools, no external dependencies
- Google Fonts (Baloo 2 + Nunito) loaded via CDN — games work offline except for fonts
- SVG illustrations hand-coded inline
- Web Audio API for sound feedback
- Pointer Events API for drag & drop (mouse + touch unified)

---

## Design System

Games follow the Lil Lub-Dub visual identity:

| Token | Value | Usage |
|---|---|---|
| Background | `#FAF8F2` | Warm cream page background |
| Primary Red | `#C53023` | Headings, primary actions |
| Coral | `#E34234` | Hover states, CTAs |
| Body text | `#4A5568` | Paragraph copy |
| Card fills | `#E2F0FE` | Interactive sky-blue elements |
| Fonts | Baloo 2 + Nunito | Display + body |

---

## File Structure

```
/
├── index.html                          ← Game launcher (GitHub Pages)
├── game1-defense-force-recruiter.html  ← Immune System game
├── game2-build-a-cell.html             ← Cell Biology game
├── design.md                           ← Lil Lub-Dub design system reference
└── README.md                           ← This file
```

---

## Adding More Games

Each game follows the same pattern:
1. Single `.html` file, no external assets
2. Brand colors and fonts from the design system above
3. Toast notifications for fun facts (13s display time)
4. End screen with accuracy stats and restart

Topics planned: Genetics & DNA · Nervous System · Digestive System · Respiratory System
