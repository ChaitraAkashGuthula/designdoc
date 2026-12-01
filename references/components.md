# Akash Design Taste — Component & Placement Recipes

## 1. Buttons

- **Consumer / Warm Pill (Family style)**: `border-radius: 32px`, `padding: 0 14px`, `height: 40px`, `font-size: 15px`, `font-weight: 500`, `letter-spacing: -0.09px`, `gap: 8px`.
  - Primary: `background: #171717`, `color: #ffffff`, `box-shadow: none`.
  - Secondary: `background: #f6f4ef`, `color: #121212`.
- **Sharp Editorial / SaaS (Intercom / Ramp style)**:
  - Intercom: `border-radius: 4px`, `padding: 0 12px`–`14px`, `height: 40px`, `font-size: 14px`, `font-weight: 400`; primary `background: #111111`, `color: #ffffff` (hover `#0007cb`); secondary `1px solid #111111` (or `#000000`), transparent bg.
  - Ramp: `border-radius: 6px`, `padding: 12px 16px`, `font-size: 14px`, `font-weight: 400`, subtle inset highlight `0 0 2px 0 rgba(255,255,255,0.6) inset` on dark glass buttons, `10px` radius on paired email inputs (`#email`).
  - General hover: `transform: translateY(-1px)` or crisp color shift (`150ms–200ms cubic-bezier(0.2, 0, 0, 1)`). Never neon box-shadow glows.

## 2. Cards & Bento Grids

- **Feature / Bento Card**:
  - `background: var(--bg-subtle)` (or `var(--bg-surface)` with `border: 1px solid var(--border-hairline)`)
  - `border-radius: var(--radius-2xl)` (`20px`)
  - `padding: 24px` (`1.5rem`)
  - `box-shadow: var(--shadow-layer-2)`
  - Hover: `transform: translateY(-6px)`, `transition: transform var(--dur-slow) var(--ease-spring), border-color var(--dur-mid) var(--ease-ui)`.
- **Grid Rules**:
  - Always use `grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr))` or explicit `minmax(0, 1fr)` tracks so images/charts never blow out grid widths.

## 3. Tabs & Segmented Controls

- **Pill Segmented Control**:
  - Container: `display: inline-flex; gap: 4px; padding: 4px; border-radius: var(--radius-lg); background: var(--bg-muted); border: 1px solid var(--border-hairline);`
  - Tab Item: `padding: 6px 14px; border-radius: var(--radius-md); font-size: 14px; font-weight: 500; color: var(--ink-muted);`
  - Active Tab: `background: var(--bg-surface); color: var(--ink-primary); box-shadow: var(--shadow-layer-2);`

## 4. Carousels & Horizontal Tracks

- **Snap Carousel** (Modulify / Zomato / Family style):
  - Track: `display: flex; gap: 16px; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; padding-inline: 20px;`
  - Card Item: `flex: 0 0 clamp(240px, 24vw, 320px); scroll-snap-align: start;` (`78vw` on `< 680px` viewports so next card peeks).
  - Controls: Circular `36px × 36px` buttons with `1px solid var(--border-hairline)`, `background: var(--bg-surface)`, `box-shadow: var(--shadow-layer-2)`.

## 5. Navigation & Hero Placement

- **Top Navbar**: Sticky `64px` height, `backdrop-filter: blur(12px)`, `background: color-mix(in srgb, var(--bg-canvas) 82%, transparent)`, `border-bottom: 1px solid var(--border-hairline)`. Max 4–5 nav links + 1–2 right CTAs.
- **Hero Section**:
  - Max width `1240px`, `padding: 72px 20px 48px` (desktop `104px 50px 64px`).
  - Centered or 60/40 split: `[Eyebrow pill] -> [6–10 word H1] -> [1–2 line muted subcopy] -> [Primary + Secondary CTA] -> [Interactive Product UI Frame / Bento Preview]`.
- **Footer Shell**:
  - Rounded card container (`border-radius: var(--radius-shell)`, `background: var(--bg-surface)`, `box-shadow: var(--shadow-layer-5)`), multi-column links + subtle `2px` accent divider bar above copyright/theme-switcher row.

## 6. Search Shell, Drawers & Semantic Badges

- **Command Search Bar** (Ramp `#email` + Intercom crisp frame):
  - `max-width: 680px; padding: 6px; border-radius: var(--radius-xl); background: var(--bg-surface); border: 1px solid var(--border-hairline); box-shadow: var(--shadow-layer-3);`
  - Right-aligned `⌘K` mono keyboard hint (`11px`, `background: var(--bg-subtle)`).
- **Slide-Over Detail Drawer**:
  - `width: min(100%, 520px); height: 100%; background: var(--bg-surface); border-left: 1px solid var(--border-hairline); box-shadow: var(--shadow-layer-5); padding: 28px;`
  - Entrance: `translateX(24px) -> 0` over `260ms var(--ease-reveal)`.
- **Semantic Status Pills**:
  - `padding: 3px 9px; border-radius: 9999px; font-size: 12px; font-weight: 500;` using `--badge-green-*`, `--badge-blue-*`, `--badge-amber-*`, `--badge-purple-*`, or `--badge-red-*`.

