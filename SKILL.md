---
name: akash-design-taste
description: >-
  Akash's personal visual design taste system distilled from 13 reference sites
  (Family, Designjoy, Attio, Notion, Ramp, Superhuman, Intercom, Airtable,
  FamApp, Swiggy, Zomato, Modulify, Fastfolio). Mandatory on every UI, web,
  landing page, dashboard, or app design task to enforce consistent colors,
  shades, font pairings, cards, buttons, tabs, carousels, placements, and motion.
---

# Akash Design Taste System

Use this skill on **every** frontend, web, dashboard, landing page, or UI task. Never invent random palettes, generic AI gradients, or uncoordinated fonts—pick one of the calibrated **Theme Archetypes** below and pair it with the exact tokens, typography, component specs, and motion curves in `references/tokens.css` and `references/components.md`.

---

## 1. Pick One Theme Archetype Per Project

Choose the archetype that best fits the product domain, then load its CSS tokens from `references/tokens.css`:

1. **Warm Paper Editorial** *(Family, Notion, Superhuman, Intercom)* — Default for productivity, AI tools, portfolios, SaaS, docs.
   - Canvas `#FCFAF7` / `#F9F9F8` | Surface `#F7F5F2` / `#F2F0EB` | Hairline `#DEDBD5` | Ink `#141413` | Muted `#73716D`
   - Accent: Electric Blue `#1A88F8` or Mulberry `#421D24` + `#714CB6` or Kinetic Orange `#FF5600`
2. **Crisp High-Contrast SaaS** *(Attio, Airtable, Fastfolio)* — Default for B2B SaaS, CRMs, developer tools, analytics.
   - Canvas `#FFFFFF` | Surface `#F6F7F9` / `#EEEFF1` | Hairline `#E6E7EA` | Ink `#101112` | Muted `#5C5E63`
   - Accent: Attio Blue `#266DF0` or Airtable Cobalt `#0768F8` + Mint `#007D53`
3. **Obsidian & Volt** *(Ramp, Attio Dark, Superhuman Dark)* — Default for fintech, dark-mode dashboards, dev/infra products.
   - Canvas `#101112` / `#1A1919` | Surface `#1F1E1D` / `#242629` | Hairline `#2E3238` / `#32302F` | Ink `#FCFBFA` | Muted `#A39D99`
   - Accent: Acid Volt `#E4F222` (with `#1A1919` text) or Electric Blue `#266DF0` or Blaze `#FF7A36`
4. **Bold Consumer & Kinetic** *(Designjoy, Modulify, Zomato, Swiggy, FamApp)* — Default for consumer apps, marketplaces, creative studios, launches.
   - Canvas `#FFFFFF` / `#FFFDF9` | Surface `#F5F5F4` (`stone-100`) / `#FFF9E5` | Hairline `#E4E4E4` | Ink `#1C1C1C` | Muted `#6C6F74`
   - Accent: Flame Orange `#FF5A00` / `#FC4B01` or Crimson `#EF4F5F` or Indigo `#362BFF`

---

## 2. Typography & Font Pairings

Never use heavy `800`/`900` bloated headings or generic unstyled system defaults. Load via Google Fonts or `next/font`:

- **Pairing A — Editorial SaaS (Default)**:
  - Display & UI: `'Inter'` or `'Geist'` (`500`–`600`, tight tracking `-0.03em` on headings)
  - Editorial Serif Accent (pull-quotes, split-tone hero emphasis): `'Instrument Serif'` or `'Lora'` (`400`, regular or italic)
  - Mono (badges, kbd, metrics, code): `'JetBrains Mono'` or `'Geist Mono'`
- **Pairing B — Crisp Fintech / Product**:
  - Display & UI: `'Plus Jakarta Sans'` or `'IBM Plex Sans'` or `'DM Sans'` (`500`–`600`)
  - Mono: `'JetBrains Mono'`
- **Pairing C — Warm Consumer / High-Energy**:
  - Display: `'Lexend'` or `'Space Grotesk'` (`500`–`600`)
  - Body: `'Inter'` or `'DM Sans'` (`400`–`500`)

**Scale Discipline**:
- Hero `h1`: `clamp(2.5rem, 5vw, 4rem)`, `line-height: 1.06`, `letter-spacing: -0.03em`, `font-weight: 500` or `600`
- Section `h2`: `clamp(1.75rem, 3.2vw, 2.5rem)`, `line-height: 1.15`, `letter-spacing: -0.025em`
- Body: `15px–16px` (`0.9375rem–1rem`), `line-height: 1.55`
- Eyebrows / Micro-labels: `12px–13px`, `font-weight: 500` — **no** wide-tracked all-caps AI slop.

---

## 3. Component & Placement Rules

See `references/components.md` for exact CSS/Tailwind specs. Key rules:

- **Buttons**:
  - Consumer/Brand: Full pill (`999px`) | SaaS/Productivity: Crisp `8px` (`0.5rem`) or `10px` radius.
  - Primary: Solid ink (`#141413` / `#101112`) or primary accent with `1px` subtle border, `0 1px 2px rgba(0,0,0,0.06)` shadow, `translateY(-1px)` hover. Never neon box-shadow glows.
  - Secondary: `1px solid var(--border)` hairline, transparent or `#FFFFFF` bg, subtle surface tint on hover.
- **Cards & Bento**:
  - Radius `16px–20px` (outer shells/footers `24px–32px`), `24px` (`1.5rem`) padding, `1px solid var(--border)` + Attio-style ultra-subtle multi-layer shadow (`--shadow-layer-1`..`4`).
  - Hover: `-translate-y-1` to `-translate-y-2.5` with `var(--ease-spring)` or clean surface/ink shift.
  - **Never nest cards inside cards** (except inside an explicit interactive UI preview frame).
- **Tabs & Segmented Controls**:
  - Pill-track (`bg: var(--surface-subtle)`, `padding: 4px`, `radius: 10px` or `999px`) with `#FFFFFF` active pill + `--shadow-layer-2`, OR crisp `2px` underline tabs.
- **Carousels**:
  - Horizontal `snap-x snap-mandatory` track with `clamp(240px, 24vw, 320px)` card basis (`78vw` on mobile so the next card peeks), circular `36px` prev/next controls, and soft horizontal edge masks.
- **Layout & Assets**:
  - Container `max-width: 1240px`, `px-5 md:px-[50px]`, generous vertical rhythm (`py-16 md:py-28`).
  - Hero: Focused 6–10 word headline, 1–2 line subcopy, primary + secondary CTA, anchored immediately by a real interactive UI mockup or bento showcase (never generic stock photos or floating purple blobs).
  - Icons: `1.5px` stroke (Phosphor/Lucide), `20px–26px`, paired with semantic tint pills (`--badge-*-bg` / `--badge-*-fg`).

---

## 4. Motion & Interaction

- **Micro-interactions (hover, tabs, buttons)**: `180ms–220ms cubic-bezier(0.2, 0, 0, 1)`
- **Reveals (cards, modals, drawers)**: `400ms–500ms cubic-bezier(0.16, 1, 0.3, 1)`
- **Playful snap (carousel, consumer cards)**: `450ms–500ms cubic-bezier(0.22, 1, 0.36, 1)`
- **Strict rules**: Animate `transform` and `opacity` only (never `transition: all`). Always include `@media (prefers-reduced-motion: reduce)` fallbacks.

---

## 5. Responsive Breakpoints, Interactive States & Anti-Slop Checklist

- **Breakpoints**: `480px` (compact mobile), `768px` (tablet), `1024px` (small desktop), `1280px` (standard desktop), `1440px` (wide).
- **Mandatory States**: Every interactive view must handle `default`, `hover`, `focus-visible` (`2px solid var(--accent-primary)`), `empty` (clear reset CTA), `error` (inline actionable message), and `loading` (classic 12-blade radial fade spinner, never generic border spinners).
- **Hard Bans**:
  - No `transition: all`
  - No nested cards inside cards (except inside an explicit product UI preview frame)
  - No generic purple-to-blue AI gradients or glowing neon button shadows
  - No wide-tracked all-caps eyebrows
  - No horizontal overflow (`html, body { overflow-x: clip; }`)

