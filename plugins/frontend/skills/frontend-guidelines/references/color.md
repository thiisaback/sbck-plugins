# Color

## Building a palette

1. **Primitives.** For each hue in use (one neutral, the brand/primary, optionally one secondary, and the four status hues), build a ramp of 10 steps `50…900` (plus `950` for the neutral). Use OKLCH to keep perceived lightness even across hues: same L per step, adjust C, fix H. Write the final values as hex or `oklch()` (supported by all evergreen browsers).
2. **Semantic tokens.** Map primitives to roles per theme. Components never use primitives directly.
3. **Check contrast** for every text/background pair in both themes before writing the design system.

## Semantic roles

| Token | Light (typical) | Dark (typical) | Use |
|---|---|---|---|
| `--color-bg` | neutral-50 / white | neutral-950 | Page background |
| `--color-surface` | white | neutral-900 | Cards, panels |
| `--color-surface-2` | neutral-100 | neutral-800 | Nested surfaces, table stripes, inputs |
| `--color-border` | neutral-200 | neutral-700 | Dividers, input borders (inputs need 3:1 vs bg) |
| `--color-text` | neutral-900 | neutral-50 | Body text |
| `--color-text-muted` | neutral-600 | neutral-400 | Secondary text (still ≥ 4.5:1) |
| `--color-primary` | brand-600 | brand-400 | Primary actions, links |
| `--color-primary-hover` | brand-700 | brand-300 | Hover/active |
| `--color-on-primary` | white | neutral-950 | Text on primary |
| `--color-focus` | brand-500 | brand-300 | Focus ring (≥ 3:1 vs adjacent colors) |
| `--color-success/warning/danger/info` | 600–700 | 400 | Status text and icons |
| `--color-*-subtle` | 50–100 | 900–950 | Status backgrounds (alerts, badges) |

## Dark theme

- Not an inversion. Use dark neutrals (never pure `#000` for large surfaces; `#0b0d12`-like), lighten accents one or two steps, reduce saturation of large colored areas.
- Elevation in dark mode comes from lighter surfaces, not stronger shadows.
- Images and illustrations: check they still read on dark; add a subtle border to light-edged images.
- Set `color-scheme: light` / `color-scheme: dark` on `:root` per theme so native controls follow.

## Contrast (WCAG 2.2 AA)

| Element | Minimum |
|---|---|
| Body text (< 24px regular, < 18.66px bold) | 4.5:1 |
| Large text (≥ 24px, or ≥ 18.66px bold) | 3:1 |
| UI components and graphical objects (input borders, icons that carry meaning, focus ring, chart lines) | 3:1 against adjacent colors |
| Disabled controls, pure decoration, logos | No requirement (but keep disabled text legible) |

Compute the ratio with the WCAG relative-luminance formula: `L = 0.2126 R + 0.7152 G + 0.0722 B` on linearized sRGB channels (`c ≤ 0.04045 ? c/12.92 : ((c+0.055)/1.055)^2.4`), ratio `(L1 + 0.05) / (L2 + 0.05)`. When Node or Python is available, compute it with a short script instead of estimating; record the ratios in `design-system.md`.

## Using color

- 60-30-10 as a sanity check: neutrals dominate, surfaces structure, accent highlights.
- Never encode meaning by color alone: pair with an icon, text or pattern (status badges, chart series, form errors).
- Links in body text are distinguishable without color (underline) or have 3:1 against surrounding text plus a non-color cue on hover/focus.
- Chart palettes: up to 6–8 categorical colors with similar lightness and distinct hue, validated for common color-vision deficiencies; sequential ramps for magnitude; diverging ramps around a meaningful midpoint.

## Palette starting points by sector

Starting hues, not finished palettes. Always adapt to the brand.

| Sector | Primary hue | Neutral temperature | Notes |
|---|---|---|---|
| Finance, banking, insurance | Deep blue, teal | Cool | Green/red reserved for gains/losses |
| Health, wellness | Teal, soft green, calm blue | Neutral to warm | Avoid alarming reds outside errors |
| Education | Blue, violet, warm yellow accent | Warm | Friendly, high legibility |
| Developer tools, AI | Violet, electric blue, lime accent | Cool, dark-first | Monospace accents |
| E-commerce, retail | Brand-driven; strong CTA hue (orange, magenta) | Neutral | CTA must stand out from everything else |
| Food, hospitality | Terracotta, olive, mustard | Warm | Photography carries the mood |
| Government, public services | Blue, dark green | Neutral | Maximum clarity, conservative |
| Creative, agencies | Black/white + one vivid accent | Neutral | Typography leads |
| Sustainability | Green, earth, sky blue | Warm | Avoid cliché leaf-green everywhere |
| Logistics, industry, B2B ops | Navy, amber accent | Cool | Status colors are critical |
