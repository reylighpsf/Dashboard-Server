# fathur-dev Design System

Dial: ENERGY 2 / RHYTHM 2 / MOTION 1

## Design Read
Reading this as: Infrastructure & Homelab Server Console (`fathur-dev`) for self-hosters and internal ops teams, in a Modern Cloud Console style with a Graphite/Charcoal surface system and Emerald Green accent, dial ENERGY 2 / RHYTHM 2 / MOTION 1.

## Brand Mark & Wordmark
- **Mark**: Minimalist geometric dual-node rack emblem (`24x24` inline SVG) pairing a crisp Charcoal frame with an Emerald active core.
- **Wordmark**: `fathur` (weight 700) + `-dev` (weight 500, emerald accent) in **Open Sans**.

## Color Palette (Dark-Only: 2 Core Neutrals + 1 Accent)
- **Canvas (`--bg`)**: `#111417` - Primary workspace background.
- **Surface (`--surface`)**: `#181C20` - Panels, sidebar, modals, and elevated cards.
- **Surface Alt (`--surface-alt`)**: `#20262B` - Secondary controls, table headers, hover surfaces.
- **Border (`--border`)**: `#2B333A` - Structural hairlines.
- **Border Control (`--border-control`)**: `#6E7B75` - Input and button borders (3.88:1+ non-text contrast).
- **Text (`--text`)**: `#EBF0EE` - Primary foreground text (16.04:1 on canvas).
- **Muted Text (`--text-muted`)**: `#9AA6A0` - Secondary metadata and labels (6.80:1 on surface).
- **Accent (`--accent`)**: `#10B981` - Emerald Green for primary actions, active nav state, and healthy status (6.75:1 on surface; `#0A1410` text at 7.39:1).

## Typography & Radius Scale
- **Display & UI**: `Open Sans` (bundled locally via `/assets/open-sans-latin.woff2`).
- **Technical / Metrics / VMID**: `IBM Plex Mono`, system monospace fallback with `tabular-nums`.
- **Radius Hierarchy**: `6px` for inputs/buttons/tags, `10px` for cards/panels, `12px` for dialogs.
