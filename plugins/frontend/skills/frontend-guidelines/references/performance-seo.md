# Performance and SEO

## Budgets per page (first load, compressed)

| Resource | Budget |
|---|---|
| HTML | ≤ 50 KB |
| CSS (all files) | ≤ 60 KB |
| Own JS | ≤ 80 KB |
| Third-party JS | ≤ 100 KB, only on pages that use it |
| Fonts | ≤ 2 families, ≤ 4 files, WOFF2 |
| Hero image | ≤ 200 KB (AVIF/WebP with fallback) |

Targets (Core Web Vitals, "good"): LCP ≤ 2.5 s, CLS ≤ 0.1, INP ≤ 200 ms.

## Loading

- CSS in `<head>`, JS as modules (deferred by default). No render-blocking third-party scripts.
- `preconnect` only to origins used above the fold (fonts, CDN of a hero library); `preload` the LCP image (`fetchpriority="high"`) and the main font file.
- Images: correct dimensions, `width`/`height`, `srcset`/`sizes`, `loading="lazy"` below the fold (never on the LCP image), modern formats. SVG for icons and illustrations, optimized.
- No layout shift: reserve space for images, embeds, ads, async content (skeletons with the final size), fonts with `font-display: swap` and fallback metrics.
- Long lists: paginate or render in chunks; avoid layout thrashing (read then write the DOM), passive listeners for scroll/touch.
- Load third-party widgets (maps, chat, video) on interaction or when visible (facade pattern).

## SEO (sites and landing pages)

- Unique `<title>` (≤ 60 chars) and `<meta name="description">` (≤ 160 chars) per page, from the page spec.
- `<link rel="canonical">` when the final URL is known (briefing); otherwise omit and note it.
- Open Graph and Twitter tags: `og:title`, `og:description`, `og:image` (1200×630), `og:url`, `og:type`, `twitter:card`.
- Favicons: `favicon.svg` + `apple-touch-icon` (180×180); `theme-color` meta per theme.
- One `<h1>`, logical heading outline, descriptive link text, `alt` on images.
- Content in HTML, not only rendered by JS.
- Structured data (JSON-LD) when the briefing fits: `Organization`, `WebSite`, `Product`, `FAQPage`, `BreadcrumbList`, `LocalBusiness`, `Article`.
- `robots.txt` and `sitemap.xml` at the root of `frontend/` when the briefing says the site will be indexed and the domain is known.
- Pages not meant for indexing (dashboards, apps, internal tools): `<meta name="robots" content="noindex">`.

## Static checks the reviewer can do without tools

- Sum file sizes (`wc -c`) against the budgets; flag images without dimensions, missing `loading`, LCP image lazy-loaded, unused CSS/JS files linked, fonts loaded but unused, duplicate library loads.
- Check every page's head for title, description, OG, canonical, lang, viewport, theme-color.

## With tools (when Node is available and the user agreed)

- `npx --yes html-validate@8 "frontend/**/*.html"` for HTML validity (ignore rules the conventions decided otherwise and say so).
- Lighthouse (needs Chrome/Chromium) against the local server: `npx --yes lighthouse@12 <url> --only-categories=performance,seo,best-practices,accessibility --output=json --output-path=<scratch file> --chrome-flags="--headless=new" --quiet`, mobile preset (default) per page. Report the scores and the failing audits as findings with `ferramenta:lighthouse` origin.
