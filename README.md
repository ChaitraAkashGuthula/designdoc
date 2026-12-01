<div align="center">

# Akash Design Taste (`akash-design-taste`)

**A high-craft, anti-AI-slop UI/UX design system distilled from 13 benchmark products.**

[![Reference Sites](https://img.shields.io/badge/Reference_Sites-13-121212?style=flat-square)](./SKILL.md)
[![Theme Archetypes](https://img.shields.io/badge/Theme_Archetypes-4-0086FC?style=flat-square)](./references/tokens.css)
[![Components](https://img.shields.io/badge/Component_Recipes-6-FF5600?style=flat-square)](./references/components.md)
[![Motion](https://img.shields.io/badge/Motion-Spring_%26_Quart-007D53?style=flat-square)](./references/tokens.css)

*Calibrated from **Family**, **Designjoy**, **Attio**, **Notion**, **Ramp**, **Superhuman**, **Intercom**, **Airtable**, **FamApp**, **Swiggy**, **Zomato**, **Modulify**, and **Fastfolio**.*

</div>

---

## Architecture

```mermaid
flowchart LR
    A["13 Benchmark Sites"] --> B["SKILL.md<br/>Rules & Guardrails"]
    B --> C["references/tokens.css<br/>4 Archetypes + Shadows + Motion"]
    B --> D["references/components.md<br/>Buttons, Tabs, Cards, Carousels"]
    C --> E["Every Web / App / Dashboard Build"]
    D --> E
```

---

## 4 Calibrated Theme Archetypes

Pick **one** archetype per project instead of inventing random palettes or generic purple-blue AI gradients.

### 1. Warm Paper Editorial *(Default)*
*Inspired by **Family**, **Notion**, **Superhuman**, and **Intercom***

| Role | Hex | Swatch | Usage |
| :--- | :--- | :---: | :--- |
| Canvas | `#FAF9F6` | ![#FAF9F6](https://placehold.co/18x18/FAF9F6/FAF9F6.png) | Primary page background |
| Subtle Surface | `#F6F4EF` | ![#F6F4EF](https://placehold.co/18x18/F6F4EF/F6F4EF.png) | Secondary buttons, soft chips |
| Cream Band | `#F4F3EC` | ![#F4F3EC](https://placehold.co/18x18/F4F3EC/F4F3EC.png) | Editorial bento sections |
| Hairline Border | `#DEDBD5` | ![#DEDBD5](https://placehold.co/18x18/DEDBD5/DEDBD5.png) | `1px` crisp card & divider strokes |
| Primary Ink | `#121212` | ![#121212](https://placehold.co/18x18/121212/121212.png) | Headings & primary text |
| Electric Blue | `#0086FC` | ![#0086FC](https://placehold.co/18x18/0086FC/0086FC.png) | Primary links & focus rings |
| Fin Orange | `#FF5600` | ![#FF5600](https://placehold.co/18x18/FF5600/FF5600.png) | Kinetic highlights & active badges |

### 2. Crisp High-Contrast SaaS
*Inspired by **Attio**, **Airtable**, and **Fastfolio***

| Role | Hex | Swatch | Usage |
| :--- | :--- | :---: | :--- |
| Canvas | `#FFFFFF` | ![#FFFFFF](https://placehold.co/18x18/FFFFFF/FFFFFF.png) | Clean high-contrast workspace |
| Subtle Surface | `#F6F7F9` | ![#F6F7F9](https://placehold.co/18x18/F6F7F9/F6F7F9.png) | Hover rows & segmented tracks |
| Hairline Border | `#E6E7EA` | ![#E6E7EA](https://placehold.co/18x18/E6E7EA/E6E7EA.png) | Table & card borders |
| Primary Ink | `#101112` | ![#101112](https://placehold.co/18x18/101112/101112.png) | Sharp geometric headings |
| Attio Blue | `#266DF0` | ![#266DF0](https://placehold.co/18x18/266DF0/266DF0.png) | Primary CTAs & active states |

### 3. Obsidian & Volt
*Inspired by **Ramp** and **Attio Dark***

| Role | Hex | Swatch | Usage |
| :--- | :--- | :---: | :--- |
| Canvas | `#101112` | ![#101112](https://placehold.co/18x18/101112/101112.png) | Deep obsidian background |
| Elevated Surface | `#1A1919` | ![#1A1919](https://placehold.co/18x18/1A1919/1A1919.png) | Cards & modals |
| Hairline Border | `#2E3238` | ![#2E3238](https://placehold.co/18x18/2E3238/2E3238.png) | Subtle dark dividers |
| Primary Ink | `#FCFBFA` | ![#FCFBFA](https://placehold.co/18x18/FCFBFA/FCFBFA.png) | Warm off-white text |
| Acid Volt | `#E4F222` | ![#E4F222](https://placehold.co/18x18/E4F222/E4F222.png) | High-contrast primary CTA (`#1A1919` ink) |

### 4. Bold Consumer & Kinetic
*Inspired by **Designjoy**, **Modulify**, **Zomato**, **Swiggy**, and **FamApp***

| Role | Hex | Swatch | Usage |
| :--- | :--- | :---: | :--- |
| Canvas | `#FFFFFF` | ![#FFFFFF](https://placehold.co/18x18/FFFFFF/FFFFFF.png) | Bright consumer canvas |
| Stone Surface | `#F5F5F4` | ![#F5F5F4](https://placehold.co/18x18/F5F5F4/F5F5F4.png) | Tactile bento tiles |
| Primary Ink | `#1C1C1C` | ![#1C1C1C](https://placehold.co/18x18/1C1C1C/1C1C1C.png) | Punchy display headings |
| Flame Orange | `#FF5A00` | ![#FF5A00](https://placehold.co/18x18/FF5A00/FF5A00.png) | Consumer CTAs & kinetic accents |

### Semantic Status Tints

| State | Background | Foreground | Swatch |
| :--- | :--- | :--- | :---: |
| Success / Remote | `#E0FCED` | `#007D53` | ![#007D53](https://placehold.co/18x18/E0FCED/007D53.png?text=%E2%9C%93) |
| Info / Visa | `#EFF6FF` | `#155DFC` | ![#155DFC](https://placehold.co/18x18/EFF6FF/155DFC.png?text=i) |
| Priority / Gold | `#FEF3C6` | `#996F25` | ![#996F25](https://placehold.co/18x18/FEF3C6/996F25.png?text=!) |
| Alert / Error | `#FFEDEF` | `#E5533D` | ![#E5533D](https://placehold.co/18x18/FFEDEF/E5533D.png?text=%C3%97) |
| AI / Accent | `#F7F5FF` | `#5F5DE7` | ![#5F5DE7](https://placehold.co/18x18/F7F5FF/5F5DE7.png?text=*) |

---

## Typography & Motion Matrix

| Layer | Specification |
| :--- | :--- |
| **Display & UI Sans** | `Inter` / `Geist` / `Plus Jakarta Sans` / `Lexend` (`500`–`600` weight, `-0.03em` hero tracking) |
| **Editorial Serif Accent** | `Instrument Serif` / `Lora` (`400` italic for split-tone hero emphasis & pull-quotes) |
| **Mono & Data** | `JetBrains Mono` / `Geist Mono` (salary bands, equity, `⌘K` hints, status SLAs) |
| **Micro-interactions** | `150ms–200ms cubic-bezier(0.2, 0, 0, 1)` (`transform` & `opacity` only) |
| **Drawers & Reveals** | `260ms–480ms cubic-bezier(0.16, 1, 0.3, 1)` & `cubic-bezier(0.165, 0.84, 0.44, 1)` |
| **Spring Cards** | `480ms cubic-bezier(0.22, 1, 0.36, 1)` |

---

## Repository Structure

```text
akash-design-taste/
├── README.md                  # Visual overview & color/motion reference
├── SKILL.md                   # Core design rules, archetypes & anti-slop checklist
└── references/
    ├── tokens.css             # Complete CSS custom properties for all 4 archetypes
    └── components.md          # Recipes for buttons, cards, tabs, carousels & drawers
```

## Quick Install

```bash
git clone https://github.com/ChaitraAkashGuthula/designdoc.git akash-design-taste
cp -R akash-design-taste ~/.gemini/config/skills/akash-design-taste
```
