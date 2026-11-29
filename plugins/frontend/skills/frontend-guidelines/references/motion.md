# Motion and interaction

Motion explains change: where something came from, what responds to the user, what state the system is in. Decoration is the last reason to animate.

## Tokens

```css
--duration-fast: 120ms;   /* hover, press, toggles */
--duration-base: 200ms;   /* dropdowns, tooltips, small reveals */
--duration-slow: 320ms;   /* modals, drawers, page sections */
--ease-out: cubic-bezier(0.2, 0, 0, 1);       /* entering */
--ease-in: cubic-bezier(0.4, 0, 1, 1);        /* leaving */
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);  /* moving */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1); /* playful overshoot, use sparingly */
```

Entering uses ease-out, leaving uses ease-in and is ~25% faster. Nothing in UI chrome exceeds 400ms; hero choreography on landing pages may reach 800ms total.

## Personalities (pick one per direction)

| Personality | Durations | Easing | Moves | Fits |
|---|---|---|---|---|
| **Calm** | base/slow | ease-out | Fade + 4–8px translate | Corporate, health, dashboards |
| **Crisp** | fast/base | ease-out, short | Scale 0.98→1, quick fades | SaaS, dev tools |
| **Expressive** | base/slow, staggered | ease-out + spring accents | Staggered reveals, scroll-linked, larger translates | Landing pages, creative, launches |
| **Playful** | base | spring | Bounce, wiggle on success | Consumer, kids, community |

## Patterns

- **Hover/press:** color/shadow transition (fast), press `scale(0.98)`. Never shift layout on hover.
- **Reveal on scroll:** `IntersectionObserver` adds `data-revealed`, CSS transitions opacity + translate; or CSS scroll-driven animations (`animation-timeline: view()`) behind `@supports`. Content must be visible without JS (start hidden only when `js` class or `data-js` is on `<html>`).
- **Stagger:** 40–80ms between siblings, max ~6 items animated, the rest appear together.
- **Modals/drawers:** fade backdrop + translate/scale panel; `<dialog>` with `::backdrop`; exit animation before `close()`.
- **Skeletons:** for loads > 300ms; a subtle shimmer (or static under reduced motion). Avoid spinners for content areas.
- **Numbers:** count-up on KPIs only on first view, ≤ 800ms.
- **Feedback:** success check, inline field validation, toasts sliding from the edge, button loading state replacing its label.
- **Page-level:** View Transitions API (`@view-transition { navigation: auto; }`) for multi-page sites as progressive enhancement.
- **Heavy timelines** (hero sequences, scroll storytelling, pinned sections): GSAP + ScrollTrigger from libraries.md, only on pages that need it.

## Performance

Animate only `transform` and `opacity` (and `filter` sparingly). Never animate `width`, `height`, `top`, `left`, `box-shadow` on large areas. Use `will-change` only during the animation.

## Reduced motion (mandatory)

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

This block lives in `base.css` (layer `base`; the `!important` is the one allowed exception). In JS, check `matchMedia('(prefers-reduced-motion: reduce)')` before starting GSAP timelines, count-ups, autoplay carousels or parallax, and render the end state instead. Nothing flashes more than 3 times per second. Auto-moving content longer than 5s needs a pause control.
