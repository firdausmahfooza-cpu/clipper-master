# DESIGN.md: Clipp Master Mix

## Design Direction & Liveliness Dials
- **Aesthetic**: Minimalist, editorial creator workstation inspired by Linear and CapCut Web. High contrast, generous whitespace, crisp typography, zero watermarks, zero noisy gradients, and zero SaaS bloat.
- **ENERGY: 2** (Calm, precision studio feel; crisp functional contrast without hype or decorative clutter).
- **RHYTHM: 2** (Structured workspace split: collapsible left workflow rail, compact top bar with Brand Switcher, and varied module canvases tailored to each task rather than repetitive uniform card grids).
- **MOTION: 1** (Snappy 150ms cubic-bezier state transitions on tabs, drawers, and buttons; zero perpetual pulses or decorative loops; honors `prefers-reduced-motion`).

## Palette (Verified WCAG AA)
Core palette capped at 3 neutrals + 1 deliberate accent (`#1D4ED8` / `#60A5FA`), plus semantic status colors (success, warning, danger).

### Dark Theme (Default)
- Canvas background: `#0B0D10`
- Surface / Panel: `#13161B`
- Elevated surface: `#1A1E26`
- Primary text: `#F1F3F5` (17.49:1 on `#0B0D10`)
- Secondary text: `#9DA6B5` (7.39:1 on `#13161B`)
- Interactive border / input edge: `#687387` (3.79:1 on `#13161B`)
- Subtle structural divider: `#252A34`
- Primary accent (button fill): `#1D4ED8` with `#FFFFFF` label (6.70:1)
- Accent text / active link: `#60A5FA` (7.65:1 on `#0B0D10`)
- Semantic status: Success `#34D399` (10.12:1), Warning `#FBBF24` (11.66:1), Danger `#F87171` (7.03:1)

### Light Theme
- Canvas background: `#F8F9FB`
- Surface / Panel: `#FFFFFF`
- Elevated surface: `#EEF1F6`
- Primary text: `#111418` (17.53:1 on `#F8F9FB`)
- Secondary text: `#525C6A` (6.78:1 on `#FFFFFF`)
- Interactive border / input edge: `#707B8F` (4.27:1 on `#FFFFFF`)
- Subtle structural divider: `#DFE4EC`
- Primary accent (button fill): `#1D4ED8` with `#FFFFFF` label (6.70:1)
- Accent text / active link: `#1D4ED8` (6.36:1 on `#F8F9FB`)
- Semantic status: Success `#047857` (5.48:1), Warning `#B45309` (5.02:1), Danger `#B91C1C` (6.47:1)

## Typography & Hierarchy
- **UI & Strategic Prose**: `Plus Jakarta Sans`, `Inter`, system-ui, sans-serif.
- **Technical & Timestamps / Scores**: `JetBrains Mono`, ui-monospace, monospace (tabular-nums for scores, durations, and metrics).
- **Radius Hierarchy**:
  - Inputs & compact buttons: `8px`
  - Panels & cards: `10px`
  - Modals & video canvas frames: `12px`
  - Status indicators only: `6px` or subtle pill when showing real state.
- **Dose Caps**: Zero backdrop-filter glassmorphism on cards/sidebars (at most 1 modal overlay if needed). Zero glowing box-shadows.
- **Language Policy**: App UI and strategic outputs in natural Bahasa Indonesia; generative image and video prompts in precise English with brief Indonesian usage notes.
