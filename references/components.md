# Senior UI/UX Component & Layout Recipes

## 1. Layout & Container Rules

- `html, body { overflow-x: clip; }`
- Container: `width: 100%; max-width: 1240px; margin-inline: auto; padding-inline: clamp(20px, 4vw, 48px);`
- Grid tracks with media or charts: `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));` (prevents horizontal blowout).

## 2. Buttons

- **Primary**: `height: 38px–42px; padding: 0 16px; border-radius: var(--radius-pill)` (consumer) or `var(--radius-md)` (SaaS). `background: var(--accent-primary); color: var(--accent-ink); border: 1px solid transparent; font-size: 14px; font-weight: 500; box-shadow: var(--shadow-layer-1);`
  - Hover: `transform: translateY(-1px); opacity: 0.92; transition: transform var(--dur-fast) var(--ease-ui), opacity var(--dur-fast) var(--ease-ui);`
- **Secondary**: `background: var(--bg-surface); color: var(--ink-primary); border: 1px solid var(--border-hairline);`
  - Hover: `background: var(--bg-subtle); border-color: var(--border-strong);`

## 3. Cards & KPI Tiles

- `background: var(--bg-surface); border: 1px solid var(--border-hairline); border-radius: var(--radius-2xl); padding: 20px 24px; box-shadow: var(--shadow-layer-2);`
- **Never nest cards inside cards.** Keep KPI metrics clean (`tabular-nums`, concise label in sentence case, zero decorative icons or borders inside the card).

## 4. Segmented Tabs & Navigation

- **Sticky Navbar**: `height: 64px; background: color-mix(in srgb, var(--bg-canvas) 86%, transparent); backdrop-filter: blur(12px); border-bottom: 1px solid var(--border-hairline);`
- **Segmented Pill Tabs**: `display: inline-flex; gap: 4px; padding: 4px; border-radius: var(--radius-lg); background: var(--bg-muted); border: 1px solid var(--border-hairline);`
  - Active item: `background: var(--bg-surface); color: var(--ink-primary); border-radius: var(--radius-md); box-shadow: var(--shadow-layer-1);`

## 5. Carousels & Drawers

- **Scroll-Snap Track**: `display: flex; gap: 16px; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none;` with `flex: 0 0 clamp(240px, 24vw, 320px); scroll-snap-align: start;` (`78vw` on mobile).
- **Slide-Over Drawer**: `width: min(100%, 520px); height: 100%; background: var(--bg-surface); border-left: 1px solid var(--border-hairline); box-shadow: var(--shadow-layer-4); padding: 28px;` entering with `translateX(24px) -> 0` over `260ms var(--ease-reveal)`.

## 6. Classic 12-Blade Radial Fade Spinner

Use for all loading states instead of generic rotating border circles:
- 12 radial blades (`2px × 6px`), `currentColor`, staggered `1s linear infinite` opacity fade, plus `<span class="sr-only">Loading</span>`.
