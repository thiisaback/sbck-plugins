# Visual styles

A catalog for proposing visual directions. A direction = one style (sometimes two, blended) + a palette (color.md) + a font pairing (typography.md) + a motion personality (motion.md). Pick styles that fit the product, the audience and the tone of the briefing, not trends.

## How to propose 3 directions

- Make them **genuinely different** along at least two axes: density (airy ↔ dense), temperature (warm ↔ cool), shape (sharp ↔ round), contrast (soft ↔ bold), personality (sober ↔ expressive).
- One direction is the **safe fit** (closest to the briefing and to category norms), one is the **elevated fit** (same goals, more distinctive), one is the **bold fit** (stretches the brand while respecting constraints). Say which is which.
- Each direction gets a name, a one-line concept, the reasoning tied to the briefing (audience, tone, references), and its risks.
- If the user gave brand colors or fonts, every direction uses them; directions vary the rest.
- Every direction must pass the non-negotiables (contrast in both themes, legibility, touch targets). A style is never an excuse for low contrast.

## Catalog

| Style | Traits | Fits | Avoid when |
|---|---|---|---|
| **Minimal sober** | Lots of white space, neutral palette + one accent, thin borders, subtle shadows, 1–2 weights | SaaS, B2B, consulting, documentation | The brand must feel playful or loud |
| **Editorial** | Strong serif or display headlines, generous measure, asymmetric grid, large imagery, rules and captions | Content, media, premium brands, portfolios, institutional | Dense data screens |
| **Swiss / grid** | Rigorous grid, grotesque sans, strong hierarchy by size and weight, flat color blocks | Agencies, architecture, events, design-led products | Warm, emotional audiences |
| **Soft modern** | Rounded corners (12–20px), soft layered shadows, pastel surfaces, friendly sans | Consumer apps, health, education, fintech for individuals | Enterprise tools that need density |
| **Bold / brutalist-lite** | Thick borders, hard shadows, saturated flat colors, oversized type, visible structure | Startups, creative tools, youth brands, launches | Conservative or regulated sectors |
| **Glass / depth** | Translucent surfaces with `backdrop-filter`, blurred gradients behind, light borders | Landing heroes, product showcases, media players | Text-heavy surfaces (contrast risk); use only on decorative layers |
| **Dark premium** | Dark-first, deep neutrals, one luminous accent, fine gradients, restrained motion | Developer tools, AI products, luxury, gaming-adjacent | Audiences that read long text in daylight |
| **Corporate trust** | Blue/neutral palette, conservative radius (4–8px), clear iconography, structured sections | Banking, insurance, government, legal, healthcare institutions | Products that must look disruptive |
| **Data-dense pro** | Compact spacing scale, tabular numerals, muted surfaces, color reserved for status and series | Dashboards, admin panels, analytics, ops tools | Marketing pages |
| **Organic / warm** | Earth tones, textured or grain backgrounds, rounded serif or humanist sans, hand-drawn accents | Food, wellness, sustainability, crafts, hospitality | Technical or financial products |
| **Playful** | Vivid multi-color palette, illustrations, bouncy motion, chunky rounded type | Kids, games, community, consumer social | Anything where errors are costly (finance, health records) |
| **Retro-tech / terminal** | Monospace accents, grid lines, scanline or dot textures, neon accent on dark | Developer communities, hackathons, crypto, niche tech | Mainstream audiences |

## Fit by frontend type

- **Landing page / site:** expressive styles are allowed; the hero carries the direction. Conversion beats decoration: one primary CTA per view.
- **Dashboard:** start from *Data-dense pro* or *Minimal sober* and inject brand only through accent color, typography and the shell. Color is information there.
- **CRUD app:** *Minimal sober*, *Soft modern* or *Corporate trust*. Forms and tables must stay calm; personality goes to empty states, onboarding and the shell.
- **Standalone component:** inherit the host project's design system when one exists; otherwise *Minimal sober*.

## Anti-patterns

- Gradients on body text, text over busy images without an overlay, glass panels holding long text.
- More than one accent color competing for attention; more than 3 font families.
- Decorative motion on every element; parallax on content the user must read.
- Generic "AI look": purple-to-blue gradient hero + floating 3D blobs + centered everything, unless the briefing asks for it.
- Placeholder stock-photo vibes; prefer real product UI, illustrations or abstract shapes built in CSS/SVG.
