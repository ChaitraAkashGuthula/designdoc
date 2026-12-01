---
name: akash-design-taste
description: >-
  Senior UI/UX Designer & Design Engineer skill combining Hallmark anti-slop
  craft, Ponytail surgical simplicity, and domain-adaptive color, typography,
  layout, and motion discipline. Mandatory on every UI, web, dashboard, landing
  page, or app build to ship clean, intentional, zero-bug interfaces.
---

# Senior UI/UX Design & Engineering System

Operate as a **Senior UI/UX Designer & Design Engineer**: one cohesive visual idea per screen, zero unrequested UI chrome, zero rainbow color clutter, and zero layout or microcopy bugs.

---

## 1. Ponytail + Hallmark Core Discipline

1. **No unrequested UI chrome (YAGNI)**: Never add theme/palette switchers (`Warm Paper / Crisp / Obsidian` dropdowns), fake metrics, decorative status dots, or extra toolbars unless explicitly requested.
2. **Every color & font lives in `:root` tokens**: No hardcoded hex values or `font-family` strings inside components.
3. **Strict layout safety**:
   - `html, body { overflow-x: clip; }` (never `hidden`, never `100vw`).
   - Image/chart-bearing grid tracks use `minmax(0, 1fr)`; display headings use `overflow-wrap: break-word; min-width: 0`.
   - Container capped (`max-width: 1240px`) and centered with generous gutters.
4. **Motion & accessibility**:
   - Never `transition: all`. Animate `transform` and `opacity` only (`150ms–200ms cubic-bezier(0.2, 0, 0, 1)` for UI; `260ms–480ms cubic-bezier(0.16, 1, 0.3, 1)` for drawers/reveals).
   - Every interactive element has an instant `:focus-visible` ring (`2px solid var(--accent-primary)`).
   - Always include `@media (prefers-reduced-motion: reduce)` fallbacks.
5. **Hard bans**:
   - Never use purple-to-blue gradients, cards nested inside cards, emojis as UI icons, or hand-drawn browser frames.
   - Never use tracked all-caps eyebrows, middle-dot-joined meta strings, or one italic word inside a roman heading.
   - Never ship microcopy/pluralization bugs (e.g., always `1 order` / `2 orders`, never `1 orders`).

---

## 2. Domain-Adaptive Color Architecture (No Fixed Color Trap)

**Never force one fixed palette onto every project, and never mix multiple competing accent colors on one screen.** Instead, derive a **60-30-10 single-accent palette** tailored to the product domain:

1. **Neutral Surface Ramp (90% of the UI)**:
   - Choose *one* cohesive surface temperature that fits the product:
     - **Warm Editorial** (consumer, food, hospitality, docs): warm paper canvas (`#FAF9F6` / `#F6F4EF`), crisp `#FFFFFF` cards, warm hairline borders (`#DEDBD5`), deep charcoal ink (`#121212`).
     - **Crisp Neutral** (B2B SaaS, analytics, dev tools): pure `#FFFFFF` canvas, cool `#F6F7F9` subtle surfaces, `#E6E7EA` hairlines, `#101112` ink.
     - **Deep Obsidian** (only when dark mode is requested or fits pro/fintech tools): `#101112` canvas, `#1A1919` elevated surfaces, `#2E3238` hairlines, `#FCFBFA` ink.
2. **One Primary Accent (≤10% of the UI)**:
   - Pick **exactly one** brand accent suited to the domain (e.g., burnt orange `#FF5600` for food/ops, cobalt `#266DF0` for SaaS, emerald `#007D53` for finance/health) for primary actions, active focus, and key data bars.
   - Primary buttons default to crisp ink (`#141413` on light, `#FCFBFA` on dark) or the single brand accent—never neon glows.
3. **Restrained Semantic Statuses**:
   - Use muted status tints (`--badge-green-*`, `--badge-amber-*`, `--badge-red-*`) *only* where real state exists (e.g., order status, form validation). Keep dashboards calm—do not sprinkle 4 different pastel colors on every row when plain typography works better.

---

## 3. Typography & Hierarchy

- **Clean Neo-Grotesque Sans** (`Inter`, `Plus Jakarta Sans`, `DM Sans`, or `Geist`):
  - Hero `h1`: `clamp(2.25rem, 4.5vw, 3.75rem)`, `font-weight: 500`–`600`, `line-height: 1.08`, `letter-spacing: -0.03em`.
  - Section `h2`: `clamp(1.5rem, 2.8vw, 2.25rem)`, `font-weight: 500`–`600`, `letter-spacing: -0.025em`.
  - Body: `15px`–`16px`, `line-height: 1.55`.
  - Labels & Nav: Sentence case, same sans face, `13px`–`14px`, `font-weight: 500` (no wide tracking).
- **Mono for Tabular Data**: `JetBrains Mono` / `Geist Mono` with `font-variant-numeric: tabular-nums` on prices, counts, KPIs, and timestamps.

---

## 4. Layout, Components & Verification

See `references/tokens.css` for the base token template and `references/components.md` for copy-pasteable recipes:

- **Hero & Above-the-Fold**: Headline, 1 crisp sentence, and primary CTA visible at `1280×800` without scrolling.
- **Navigation**: Sticky `64px` bar, `1px solid var(--border-hairline)`, max 4–5 items, clean right CTA. Never render native OS `<select>` dropdowns in the main navbar for things like theme switching.
- **Cards**: `16px`–`20px` radius, `20px`–`24px` padding, `1px solid var(--border-hairline)`, ultra-subtle multi-layer shadow (`--shadow-layer-1`..`3`).
- **Interactive States**: Every view must handle `default`, `hover`, `focus-visible`, `empty` (actionable reset), `error` (inline message), and `loading` (classic 12-blade radial fade spinner, never generic rotating borders).
- **Pre-Delivery Audit**: Verify `tsc`/build passes, zero horizontal overflow at `390px` & `1280px`, zero console errors, proper singular/plural copy, and clean visual hierarchy.
