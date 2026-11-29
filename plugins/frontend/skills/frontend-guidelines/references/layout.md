# Layout and responsiveness

## Spacing

Base unit 4px, tokens on a scale (not every multiple):

```css
--space-1: 0.25rem;  --space-2: 0.5rem;  --space-3: 0.75rem; --space-4: 1rem;
--space-5: 1.5rem;   --space-6: 2rem;    --space-7: 2.5rem;  --space-8: 3rem;
--space-9: 4rem;     --space-10: 6rem;   --space-11: 8rem;   --space-12: 10rem;
```

- Related things closer than unrelated things (proximity is the cheapest hierarchy).
- Section padding on sites: `clamp(var(--space-8), 8vw, var(--space-11))`. Dashboards use a compact subset (`--space-2` to `--space-6`).
- Consistent internal padding per component size (sm/md/lg), not per instance.

## Grid and containers

- Content container: `max-inline-size: 1200px` (sites) or full-width fluid (dashboards), `padding-inline: clamp(1rem, 4vw, 2rem)`.
- 12-column grid on desktop for sites, collapsing to 4 on mobile; prefer `grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr))` for card lists.
- Container queries (`container-type: inline-size`) for components that live in variable-width slots (cards, widgets).
- Dashboards: shell with sidebar (collapsible below `lg`) + top bar + content grid of widgets; widgets span columns by importance.

## Breakpoints (mobile-first, `min-width`)

| Token | Width | Typical change |
|---|---|---|
| `sm` | 40em (640px) | Two-column forms, larger type |
| `md` | 48em (768px) | Tablet: two-column content, visible secondary nav |
| `lg` | 64em (1024px) | Desktop: sidebar visible, full nav, multi-column grids |
| `xl` | 80em (1280px) | Wider containers, more columns in dashboards |

CSS custom properties cannot be used inside media queries; write the `em` values directly and keep them in sync with this table and `design-system.md`.

## Responsive behavior

- Works from 320px wide without horizontal scroll (except data tables inside their own scroll container with a visible cue).
- Navigation: full nav on `lg+`; a menu button (`aria-expanded`, `aria-controls`) below it. The mobile menu traps no focus unless it is modal; closes on Escape.
- Tables on mobile: horizontal scroll with sticky first column, or transform to stacked cards when rows are read individually.
- Touch targets ≥ 44×44 CSS px with ≥ 8px between them. Hover-only affordances must have a touch/keyboard equivalent.
- Respect safe areas on mobile (`env(safe-area-inset-*)`) for fixed bars.
- Images: `srcset`/`sizes` or `<picture>`; `aspect-ratio` on media containers to avoid layout shift.
- Test widths: 320, 375, 768, 1024, 1440.

## Visual hierarchy

- One focal point per view (hero headline, primary KPI, main form).
- Size, weight, color and space create hierarchy; use at most 3 levels per block.
- Align to a few edges; ragged alignments look accidental.
- F-pattern for text-heavy pages, Z-pattern for sparse landing sections; dashboards put the most important KPI top-left.
