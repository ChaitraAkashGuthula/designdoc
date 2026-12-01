<div align="center">

# Senior UI/UX Design System

**A disciplined UI/UX design & engineering skill combining anti-slop craft, surgical simplicity, and domain-adaptive tokens.**

[![Architecture](https://img.shields.io/badge/Architecture-60--30--10_Single_Accent-121212?style=flat-square)](./SKILL.md)
[![Tokens](https://img.shields.io/badge/Tokens-CSS_Custom_Properties-007D53?style=flat-square)](./references/tokens.css)
[![Components](https://img.shields.io/badge/Components-Zero_Bloat_Recipes-266DF0?style=flat-square)](./references/components.md)

</div>

---

## Core Philosophy

```mermaid
flowchart LR
    A["Domain & Product Context"] --> B["SKILL.md<br/>Anti-Slop Craft + Surgical Simplicity"]
    B --> C["references/tokens.css<br/>1 Neutral Ramp + 1 Brand Accent"]
    B --> D["references/components.md<br/>Clean Primitives & States"]
    C --> E["Zero-Bug Production UI"]
    D --> E
```

1. **No Fixed Color Trap**: Every project derives **one** neutral surface ramp (Warm Paper, Crisp Neutral, or Deep Obsidian) and **one** domain-appropriate primary accent—never rainbow color clutter or unrequested theme-switcher dropdowns.
2. **Anti-AI-Slop Floor**: `:root` tokens only, `overflow-x: clip`, `minmax(0, 1fr)` grid tracks, instant `:focus-visible`, `prefers-reduced-motion` support, no `transition: all`, no nested cards, no purple-blue gradients.
3. **Surgical Simplicity**: Shortest clean DOM, native HTML/CSS before heavy JS, zero fake metrics, and clean pluralized microcopy.

---

## Color & Elevation System

| Layer | Role | Guidance |
| :--- | :--- | :--- |
| **Neutral Ramp (90%)** | Canvas, surface, hairlines, ink | Choose Warm (`#FAF9F6`), Crisp (`#FFFFFF`), or Obsidian (`#101112`) once per product |
| **Primary Accent (≤10%)** | Primary CTA, active focus, key bars | Pick **one** domain accent; never mix competing brand hues |
| **Semantic Tints** | Success, warning, danger, info | Muted bg + high-contrast fg strictly for real state, never decoration |
| **Elevation** | Multi-layer subtle shadows | `0 1px 2px` to `0 8px 20px` soft shadows + `1px` hairline borders |

---

## Repository Structure

```text
.
├── README.md                  # System overview & philosophy
├── SKILL.md                   # Senior UI/UX rules, craft floor & pre-delivery audit
└── references/
    ├── tokens.css             # Domain-adaptive CSS custom property template
    └── components.md          # Production recipes for layout, buttons, cards & drawers
```

## Quick Install

```bash
git clone https://github.com/ChaitraAkashGuthula/designdoc.git design-taste
cp -R design-taste ~/.gemini/config/skills/akash-design-taste
```
