# BOKID Agency

A premium, concept-driven portfolio website featuring infinite virtual scroll, FLIP-based view transitions, and a custom physics-driven animation engine — all built in a single HTML file with zero dependencies.

![BOKID Agency](https://img.shields.io/badge/BOKID-Agency-black?style=for-the-badge)

## Overview

BOKID is a high-end digital studio portfolio built from scratch with vanilla HTML, CSS, and JavaScript. No frameworks, no libraries, no build tools — just raw code engineered for maximum performance and visual impact.

## Features

### Three View Modes
- **Vertical** — Centered column scroll with synchronized counter-scrolling title sidebar
- **Horizontal** — Lateral gallery with varying aspect ratios and computed margins
- **Grid** — Responsive multi-column layout with hover overlay system

### Core Engine
- **Virtual Scroll** — Custom physics engine using exponential damping (`Math.expm1`) for frame-rate-independent smooth scrolling
- **Infinite Loop** — All views scroll infinitely via DOM element recycling and modular arithmetic wrapping — no duplicated HTML markup
- **Snap-to-Center Selection** — After scroll idle, items smoothly snap to viewport center with persistent selection across mode switches
- **FLIP Transitions** — Animated morphing between view modes — captures old positions, computes new layout, animates the delta with cubic-bezier easing

### Interaction Design
- **Custom Cursor** — Exponential-smoothing cursor with `mix-blend-mode: difference` and hover expansion
- **Grayscale-to-Color** — All project images start desaturated, transitioning to full color on hover (CSS filter approach inspired by WebGL shader patterns)
- **Line Reveal Animations** — Text elements use the `ln_`/`ln` split-text pattern with `translateY(102%)` reveal on scroll
- **Counter-Scroll Title Sidebar** — Project names scroll opposite to the main viewport with infinite repeating and lerp-smoothed tracking
- **Grid Hover Overlay** — `clip-path: inset()` reveal with large typography overlay and metadata bar
- **Real-Time Sidebar Tracking** — Title sidebar updates every frame during fast scrolling, not just on snap

### Layout System
- **12-Column CSS Grid** — Uses CSS custom properties for responsive grid math: `--c`, `--g`, `--mx`
- **Uniform Row Heights** — Grid mode calculates max height per row to prevent overlap
- **Responsive Breakpoints** — Adapts across desktop, tablet, and mobile with progressive feature degradation

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | Semantic HTML5 |
| Styling | Vanilla CSS with CSS Custom Properties |
| Animation | Vanilla JavaScript (requestAnimationFrame loop) |
| Scroll Physics | Custom exponential damping engine |
| Transitions | FLIP technique (First, Last, Invert, Play) |
| Dependencies | **None** |

## File Structure

```
bokid/
├── index.html    # Complete single-file application
└── README.md     # This file
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/jcreatvz/bokid.git
   ```

2. Open `index.html` in any modern browser. That's it — no build step, no install, no server required.

## Browser Support

- Chrome 90+
- Firefox 90+
- Safari 15+
- Edge 90+

## Design & Development

Designed and developed by **JC Lutao** ([@jcreatvz](https://github.com/jcreatvz))

## License

All rights reserved. © 2026 BOKID
