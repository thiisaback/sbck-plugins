---
name: frontend-guidelines
description: Design, UX, accessibility and code guidelines for professional vanilla HTML/CSS/JS frontends - visual styles, palettes, typography, layout, motion, components, usability heuristics, WCAG 2.2 AA, performance, SEO and approved CDN libraries. Load before designing, generating or reviewing any HTML/CSS/JS interface, inside or outside the /frontend:* commands.
---

# frontend guidelines

The knowledge base of the frontend plugin. Read only the references the task needs; each file is self-contained.

| Reference | Read when |
|---|---|
| [references/code-conventions.md](references/code-conventions.md) | Writing or reviewing any frontend code. **Always read before generating code.** |
| [references/styles.md](references/styles.md) | Proposing visual directions or judging a visual identity |
| [references/color.md](references/color.md) | Building a palette, dark theme or checking contrast |
| [references/typography.md](references/typography.md) | Choosing fonts, type scale, text rhythm |
| [references/layout.md](references/layout.md) | Grid, spacing, breakpoints, responsive behavior |
| [references/motion.md](references/motion.md) | Animations, transitions, interactions |
| [references/components.md](references/components.md) | Building or reviewing interactive components |
| [references/ux.md](references/ux.md) | Flows, heuristics, states, forms, microcopy, dashboards |
| [references/accessibility.md](references/accessibility.md) | Generating or reviewing anything users interact with |
| [references/performance-seo.md](references/performance-seo.md) | Page weight, loading, metadata, indexing |
| [references/libraries.md](references/libraries.md) | Before adding any third-party script, style or font |

## Non-negotiables

These hold for every generated interface, whatever the style:

1. Vanilla HTML, CSS and JS with ES modules; third-party code only from [libraries.md](references/libraries.md), pinned, via CDN. No build step.
2. Semantic HTML first; JS enhances. Content that matters for SEO or reading is in the HTML, not injected.
3. Every color, size, radius, shadow and duration comes from `css/tokens.css`. No magic values in page CSS.
4. Light and dark themes, both meeting WCAG 2.2 AA contrast.
5. Mobile-first and usable from 320px wide; touch targets at least 44×44 CSS px (24×24 minimum per WCAG).
6. Keyboard-operable, visible focus, `prefers-reduced-motion` respected.
7. Every data-driven view has loading, empty, error and success states.
8. Data from APIs or users is rendered with `textContent` or escaped; never raw `innerHTML`.
