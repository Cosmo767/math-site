# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development

No build step. Open HTML files directly in a browser:

```
open index.html
open Geometry_cheat_sheet2.html
```

## Project structure

Static HTML-only site. No framework, no package manager.

- `index.html` — hub/landing page linking to all tools
- `Geometry_cheat_sheet2.html` — main cheat sheet with 7 tabs
- `geometry_lessons_1.html` — Coordinate Plane Unit: Transformations (live canvas), Equation of a Circle, Completing the Square (3 tabs)
- `geometry_lessons_2.html` — Conics & Circle Theorems: Parabolas, Inscribed Angles, Tangent Lines, Inscribed Quadrilaterals (4 tabs)
- `construction-guide.html` — animated compass constructions on dark canvas: Angle Bisector, Perpendicular from a Point (2 tabs)
- `incircle.html` — draggable incircle visualization; parchment style, shows angle bisectors meeting at the incenter

Page linked from `index.html` but not yet created:
- `geometry-reasons-v4.html` — animated proof-reasons diagrams

## Design system

All pages share a CSS custom property palette defined in `:root`:

| Variable    | Value     | Role                        |
|-------------|-----------|-----------------------------|
| `--ink`     | `#1a1a1a` | Primary text, borders       |
| `--paper`   | `#faf8f4` | Page background             |
| `--rule`    | `#e8e4dc` | Subtle dividers/borders     |
| `--soft`    | `#f0ece4` | Section backgrounds, footer |
| `--muted`   | `#7a7060` | Secondary/label text        |
| `--accent`  | `#c84b2f` | Red — angles, primary CTAs  |
| `--accent2` | `#2e6b9e` | Blue — segments, secondary  |
| `--accent3` | `#2a7a4b` | Green — algebra/polygon     |
| `--hover`   | `#ebe7df` | Hover state backgrounds     |

Typography (Google Fonts):
- `DM Serif Display` — headings, card titles
- `DM Sans` — body text
- `DM Mono` — labels, formulas, pills, monospace content

## Component patterns

**Cards** (used in both pages): `.card > .card-accent + .card-body + .card-footer`. The `.card-accent` is a 3px colored bar (set `background` inline). Featured cards use `.card.featured` and go full-width (`grid-column: 1 / -1`) with a vertical accent bar.

**Tabs** (cheat sheet): `onclick="show('id')"` calls `show(id)` which toggles `.active` on `.section` and `.tab` elements. Section IDs are prefixed `sec-` (e.g. `sec-proofs`).

**Q&A accordion**: `onclick="toggle(this)"` on `.qa-q` toggles `.open` on the adjacent `.qa-a` and the button itself.

**Section dividers**: `.section-label` with `grid-column: 1 / -1` and a `.rule-line` flex child for the horizontal rule.

**Tables**: `.proof` (two-column proof steps), `.criteria` (congruence/similarity criteria), `.rules` (transformation coordinate rules).

**Formula boxes**: `.formula` — monospace, left-bordered with `--accent`.

## Print support

`Geometry_cheat_sheet2.html` has a `@media print` block that shows all sections and hides tabs — no extra work needed when adding new sections.
