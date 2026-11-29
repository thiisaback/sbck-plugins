# Typography

## Rules

- At most 2 families (display + text), plus a monospace when code or tabular IDs appear. A single variable family is often enough.
- Body text 16px minimum (`1rem`); 15px only in data-dense UIs and never for long reading. Line height 1.5–1.7 for body, 1.1–1.25 for headings.
- Line length 60–75 characters for reading (`max-inline-size: 68ch`).
- Fluid headings with `clamp()`; body size stays fixed or nearly fixed.
- Weights: load only the ones used (typically 400, 500/600, 700). Prefer variable fonts.
- Numbers in tables, KPIs and prices: `font-variant-numeric: tabular-nums`.
- Never justify text on the web; avoid all-caps for more than a few words (add `letter-spacing: 0.04–0.08em` when used).
- Text must resize to 200% without loss of content (use `rem`, not `px`, for font sizes).

## Type scale

Pick a ratio by density: 1.125 (dense apps), 1.2 (apps and dashboards), 1.25 (sites), 1.333 (editorial and landing heroes).

Example with ratio 1.25 and base 16px, as tokens:

```css
--text-xs: 0.8rem;      /* 12.8px — captions, only non-essential */
--text-sm: 0.875rem;    /* 14px — secondary UI text */
--text-base: 1rem;      /* 16px */
--text-lg: 1.25rem;     /* 20px */
--text-xl: 1.563rem;    /* 25px */
--text-2xl: clamp(1.6rem, 1.2rem + 1.6vw, 1.953rem);
--text-3xl: clamp(1.9rem, 1.3rem + 2.6vw, 2.441rem);
--text-4xl: clamp(2.2rem, 1.2rem + 4.4vw, 3.815rem);
```

## Loading fonts

- Google Fonts with `<link rel="preconnect" href="https://fonts.googleapis.com">` and `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>`, one stylesheet request with all families, `display=swap`.
- Or self-host in `assets/fonts/` as WOFF2 with `@font-face` + `font-display: swap`, preloading only the main text weight.
- Always declare a fallback stack with similar metrics (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`), and `size-adjust` overrides when the swap shift is visible.

## Pairings (Google Fonts)

| Display | Text | Personality | Fits |
|---|---|---|---|
| Inter | Inter | Neutral, precise | SaaS, dashboards, apps |
| Manrope | Inter | Modern, slightly geometric | Fintech, B2B |
| Plus Jakarta Sans | Plus Jakarta Sans | Friendly modern | Startups, consumer apps |
| DM Sans | DM Sans | Clean, approachable | Apps, education |
| Space Grotesk | Inter | Technical with character | Dev tools, AI, tech launches |
| Sora | Inter | Futuristic, round | AI, crypto, product launches |
| Outfit | Source Sans 3 | Geometric, soft | Health, wellness |
| Playfair Display | Source Sans 3 | Classic editorial | Premium, law, institutional |
| Fraunces | Inter | Warm editorial, quirky | Food, hospitality, lifestyle |
| DM Serif Display | DM Sans | Elegant contrast | Portfolios, fashion, real estate |
| Instrument Serif | Inter | Refined, contemporary | Agencies, premium SaaS |
| Libre Baskerville | Lato | Traditional, trustworthy | Publishing, education |
| Archivo Black | Archivo | Bold, compact | Bold/brutalist styles, sports |
| Syne | Inter | Expressive, artsy | Creative studios, events |
| Bricolage Grotesque | Inter | Characterful grotesque | Creative tools, communities |
| IBM Plex Sans | IBM Plex Sans (+ Plex Mono) | Engineered, corporate | Enterprise, data, government |
| Nunito | Nunito | Round, playful | Kids, community, playful apps |
| Work Sans | Work Sans | Neutral grotesque | Corporate sites, NGOs |
| Lora | Open Sans | Warm, literary | Blogs, content sites |
| JetBrains Mono | Inter | Terminal, technical | Developer communities, retro-tech |

Check that the chosen fonts support the briefing language (Latin Extended covers pt-BR accents).
