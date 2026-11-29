# Code conventions

The folder layout is defined in the `frontend-workflow` skill. This file defines how the code inside it is written.

## HTML

- `<!doctype html>`, `<html lang="…">` from the briefing language, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Head order: charset, viewport, title, description, canonical/OG (see performance-seo.md), theme bootstrap inline script, preconnects, stylesheets, module scripts.
- Landmarks: one `<header>`, `<nav>` (labelled when more than one), `<main id="conteudo">`, `<footer>`. A skip link `<a class="skip-link" href="#conteudo">` is the first focusable element.
- One `<h1>` per page; headings never skip levels.
- Buttons are `<button type="button">` (or `submit`); links are `<a href>` and navigate. Never a clickable `<div>`.
- Images: `width`/`height` attributes, meaningful `alt` (empty `alt=""` for decorative), `loading="lazy"` below the fold, `decoding="async"`.
- Icons: inline SVG with `aria-hidden="true"` and `focusable="false"`; icon-only buttons carry `aria-label`.
- Partials between markers, copied verbatim (`<!-- partial:header -->` … `<!-- /partial:header -->`).
- Indentation 2 spaces, double quotes for attributes, lowercase tags and attributes.

## Theme bootstrap

Inline in `<head>`, before the stylesheets, to avoid a flash of the wrong theme:

```html
<script>
  (() => {
    try {
      const saved = localStorage.getItem('theme');
      const dark = saved ? saved === 'dark' : matchMedia('(prefers-color-scheme: dark)').matches;
      document.documentElement.dataset.theme = dark ? 'dark' : 'light';
    } catch { document.documentElement.dataset.theme = 'light'; }
  })();
</script>
```

`js/theme.js` exports the toggle: it flips `data-theme`, saves to `localStorage` inside try/catch, updates the toggle's `aria-pressed` and label, and follows `prefers-color-scheme` changes while the user has no saved choice.

## CSS

- Cascade layers declared once, at the top of `tokens.css`: `@layer tokens, base, layout, components, pages, utilities;`. Every file puts its rules in its layer.
- Tokens are custom properties on `:root` (light) and `:root[data-theme="dark"]` (dark). Naming: `--color-bg`, `--color-surface`, `--color-text`, `--color-text-muted`, `--color-primary`, `--color-on-primary`, `--color-border`, `--color-focus`, `--color-success|warning|danger|info`; `--font-sans|display|mono`; `--text-xs…--text-4xl`; `--space-1…--space-12`; `--radius-sm|md|lg|full`; `--shadow-sm|md|lg`; `--duration-fast|base|slow`; `--ease-out|in-out|spring`; `--z-dropdown|sticky|modal|toast`.
- Semantic tokens reference primitive tokens (`--blue-600`), and components use only semantic tokens.
- Mobile-first: base styles for small screens, `@media (min-width: …)` upward, using the breakpoints in layout.md. Prefer `clamp()`, `min()`, grid `auto-fit` and container queries over many breakpoints.
- Class naming: component classes with BEM-like structure (`.card`, `.card__title`, `.card--featured`); state with attributes (`[aria-expanded="true"]`, `[data-state="loading"]`, `.is-active` only when no attribute fits).
- Native nesting allowed, at most 3 levels. No `!important` outside `utilities`. Logical properties (`margin-inline`, `padding-block`) preferred.
- Page CSS (`css/pages/<nome>.css`) scopes its rules under the page's root class (`.page-<nome>`) set on `<body>`.

## JavaScript

- ES modules only: `<script type="module" src="js/main.js"></script>` and `<script type="module" src="js/pages/<nome>.js"></script>`. Modules are deferred; no `DOMContentLoaded` needed.
- No globals. `const`/`let`, strict equality, early returns, small pure functions. Named exports.
- DOM queries scoped to a root element; event delegation for lists. Hooks for JS use `data-*` attributes (`data-action="open-menu"`), never style classes.
- Rendering data: build nodes with `document.createElement` + `textContent`, or `<template>` cloning. When a template string is unavoidable, pass every value through an `escapeHtml` helper. Never `innerHTML` with API or user data, never `eval`/`new Function`.
- Async: `async/await` with `try/catch`; every fetch shows loading, then success, empty or error. Use `AbortController` to cancel stale requests (filters, search).
- Debounce input handlers that fetch or re-render (250–300 ms).
- Persist only UI preferences in `localStorage`, always inside try/catch.
- Comments only where intent is not obvious; JSDoc on exported functions of shared modules.

## API layer (only when the briefing defines data)

`js/api/client.js` exports `request(path, options)`:

- Base URL and mock mode from a single config object at the top of the file (`API_BASE_URL`, `USE_MOCKS`), with `USE_MOCKS = true` when the briefing has no real API yet.
- Timeout via `AbortController` (default 10 s), JSON parsing, non-2xx turned into an `ApiError` with `status` and a pt-BR message.
- Mock fallback: when `USE_MOCKS` is on, or the request fails with a network error and a mock exists, it loads `data/mocks/<name>.json` and logs a `console.warn` that a mock was used.
- Auth: if the briefing defines a token, read it from one function (`getToken()`); never hardcode secrets in frontend code.

Each page's `js/api/<nome>.js` exports one function per endpoint (`listarPedidos(filtros)`), mapping API fields to what the view needs. Mocks mirror the real response shape, with realistic pt-BR data (no "lorem ipsum" in data, no real personal data).

## Third-party code

Only from [libraries.md](libraries.md), with the exact pinned URL. Load only on the pages that use it. Prefer the platform: `<dialog>`, `popover`, `details/summary`, CSS scroll-driven animations, `IntersectionObserver`, `Intl` formatters.

## Files and comments

UTF-8, LF line endings, final newline. File names in lowercase kebab-case. No commented-out code, no `console.log` left in delivered code (`console.warn` for mock fallback is allowed).
