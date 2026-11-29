# Accessibility (WCAG 2.2 AA)

Target: WCAG 2.2 level AA for every generated interface, unless the briefing raises it. This checklist is what `a11y-reviewer` verifies; generators follow it from the start.

## Perceivable

- [ ] **1.1.1** Every meaningful image has a text alternative; decorative images `alt=""`; icon-only controls have `aria-label`; charts have a text summary and data table.
- [ ] **1.2.x** Video has captions; audio has a transcript; no autoplay with sound.
- [ ] **1.3.1** Structure in markup: landmarks, headings in order, lists as lists, tables with `<th scope>` and `<caption>`, form fields with `<label>`, groups with `<fieldset>/<legend>`.
- [ ] **1.3.2** DOM order matches visual order (no `order`/absolute positioning that breaks reading order).
- [ ] **1.3.4** Works in portrait and landscape.
- [ ] **1.3.5** `autocomplete` on personal-data fields.
- [ ] **1.4.1** Color is never the only means of conveying information.
- [ ] **1.4.3** Text contrast ≥ 4.5:1 (large text ≥ 3:1), in light and dark themes, including placeholder, muted text and text over images.
- [ ] **1.4.4** Text resizes to 200% without loss.
- [ ] **1.4.10** Reflow at 320px width without two-dimensional scrolling (data tables excepted).
- [ ] **1.4.11** UI components, focus indicators and meaningful graphics ≥ 3:1 against adjacent colors.
- [ ] **1.4.12** Survives text-spacing overrides (no fixed heights clipping text).
- [ ] **1.4.13** Hover/focus content is dismissible (Escape), hoverable and persistent.

## Operable

- [ ] **2.1.1** Everything works with the keyboard; no keyboard traps (2.1.2), except modals that keep focus inside and close with Escape.
- [ ] **2.2.1/2.2.2** No time limits without control; moving/auto-updating content can be paused.
- [ ] **2.3.1** Nothing flashes more than 3 times per second; `prefers-reduced-motion` honored.
- [ ] **2.4.1** Skip link to `<main>`.
- [ ] **2.4.2** Unique, descriptive `<title>` per page ("Página — Site").
- [ ] **2.4.3** Focus order follows meaning; focus moves into opened dialogs and back to the trigger on close.
- [ ] **2.4.4** Link purpose clear from text (or text + context).
- [ ] **2.4.6** Headings and labels describe topic or purpose.
- [ ] **2.4.7** Focus always visible: `:focus-visible` ring with `--color-focus`, ≥ 2px, offset; never `outline: none` without replacement.
- [ ] **2.4.11** Focused element not fully hidden by sticky headers/footers (`scroll-padding-top`).
- [ ] **2.5.3** Visible label text is contained in the accessible name.
- [ ] **2.5.7** Dragging actions have a single-pointer alternative.
- [ ] **2.5.8** Targets ≥ 24×24 CSS px (plugin standard: 44×44).

## Understandable

- [ ] **3.1.1** `<html lang>` set; **3.1.2** `lang` on passages in another language.
- [ ] **3.2.1/3.2.2** No context change on focus or on input without warning (no auto-submit on select change).
- [ ] **3.2.3/3.2.4** Navigation and components consistent across pages.
- [ ] **3.2.6** Help mechanisms in the same place across pages.
- [ ] **3.3.1** Errors identified in text, linked to the field.
- [ ] **3.3.2** Labels or instructions for every input; format hints before the field.
- [ ] **3.3.3** Error suggestions on how to fix.
- [ ] **3.3.4** Reversible, checked or confirmed submissions for legal/financial/data-deleting actions.
- [ ] **3.3.7** No re-entering information already given in the same flow.
- [ ] **3.3.8** Authentication without cognitive tests (allow paste, password managers).

## Robust

- [ ] **4.1.2** Custom controls expose name, role, state (`aria-expanded`, `aria-selected`, `aria-pressed`, `aria-checked`); ARIA only when native HTML cannot do it; no `role` that contradicts the element.
- [ ] **4.1.3** Status messages announced via live regions (`role="status"`, `role="alert"`) without moving focus.
- [ ] Valid, unique `id`s; `aria-labelledby`/`aria-describedby`/`aria-controls` point to existing ids.

## How to verify without tools

- Read the HTML for landmarks, headings, labels, alt text, ARIA references and focusable elements.
- Read the JS for keyboard handlers, focus management, `aria-*` updates and live-region messages.
- Compute contrast from `tokens.css` for every text/background pair actually used (both themes), with a script when Node or Python is available.
- Check CSS for `outline: none`, fixed heights on text containers, hover-only reveals and missing `prefers-reduced-motion` handling.
