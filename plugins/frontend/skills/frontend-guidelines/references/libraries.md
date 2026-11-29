# Approved third-party libraries

Use the platform first. Add a library only when it saves substantial code or quality, only on the pages that need it, and only with an exact pinned version from this list. A library outside this list is allowed only when the briefing records it ("Bibliotecas"), with an exact version.

| Need | Platform first | Library (pinned) | Load |
|---|---|---|---|
| Complex animation timelines, scroll storytelling, pinned sections | CSS transitions, scroll-driven animations, Web Animations API | GSAP 3.12.5 + ScrollTrigger | `<script defer src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>` and `<script defer src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js"></script>` before the page module; use `window.gsap` inside the module |
| Charts | SVG by hand for 1–2 simple charts | Chart.js 4.4.1 | `import { Chart, registerables } from 'https://cdn.jsdelivr.net/npm/chart.js@4.4.1/+esm'` |
| Sanitizing rich HTML from an API | `textContent` (no HTML needed) | DOMPurify 3.1.6 | `import DOMPurify from 'https://cdn.jsdelivr.net/npm/dompurify@3.1.6/+esm'` |
| Maps | Static map image or link | Leaflet 1.9.4 | CSS `https://unpkg.com/leaflet@1.9.4/dist/leaflet.css` + `import 'https://unpkg.com/leaflet@1.9.4/dist/leaflet-src.esm.js'` (load on interaction or visibility) |
| Drag-and-drop reordering | Buttons to move up/down (also needed as the accessible alternative) | SortableJS 1.15.2 | `import Sortable from 'https://cdn.jsdelivr.net/npm/sortablejs@1.15.2/+esm'` |
| Fonts | System stack | Google Fonts | See typography.md |
| Icons | Inline SVG | Lucide icon set, **copied as inline SVG** (ISC license); no runtime script | — |

## Rules

- Never load a library with a floating version (`@latest`, `@3`, no version).
- When the network is available, confirm the URL answers before using it (`curl -sI <url>` returns 200). If it does not, stop and report; never switch versions silently.
- Add `crossorigin="anonymous"` and an `integrity` hash to classic `<script>`/`<link>` tags when you can compute it (`curl -s <url> | openssl dgst -sha384 -binary | openssl base64 -A`); record the hash next to the URL in `design-system.md`.
- Under `prefers-reduced-motion: reduce`, GSAP timelines are not started; the end state is rendered instead.
- Not allowed: jQuery, UI frameworks (React, Vue, Svelte, Alpine), CSS frameworks (Bootstrap, Tailwind), smooth-scroll hijacking libraries, analytics/tracking scripts not recorded in the briefing.
