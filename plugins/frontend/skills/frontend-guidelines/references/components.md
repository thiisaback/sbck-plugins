# Components

Every interactive component documents its variants, sizes and states, and its keyboard and ARIA contract. States to design for each: default, hover, focus-visible, active/pressed, disabled, loading, error (when it can fail), selected/checked (when it can be selected). Prefer native elements; the ARIA patterns below follow the WAI-ARIA Authoring Practices.

| Component | Element | Keyboard | ARIA and behavior |
|---|---|---|---|
| Button | `<button>` | Enter, Space | `aria-pressed` for toggles; loading keeps width, sets `aria-busy="true"` and `disabled` |
| Link | `<a href>` | Enter | External links: `rel="noopener"` and a visible/SR cue when opening a new tab |
| Text field | `<label>` + `<input>` | — | Visible label (never placeholder-only); hint and error linked with `aria-describedby`; `aria-invalid="true"` on error; correct `type`, `inputmode`, `autocomplete` |
| Select / combobox | `<select>` first; custom combobox only when search is required | Arrows, Enter, Escape, typeahead | Combobox pattern: `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant` |
| Checkbox / radio / switch | `<input type="checkbox|radio">`; switch = checkbox with `role="switch"` | Space; arrows inside radio group | Group in `<fieldset>` + `<legend>` |
| Modal | `<dialog>` + `showModal()` | Escape closes; Tab stays inside | `aria-labelledby` the title; focus first meaningful control; return focus to the trigger on close; no background scroll |
| Drawer / mobile menu | `<dialog>` (modal) or disclosure (non-modal) | Escape closes | Trigger has `aria-expanded` and `aria-controls` |
| Dropdown menu | `<button>` + list, or `popover` | Arrows, Home/End, Escape | Menu-button pattern; for simple navigation lists use a disclosure instead of `role="menu"` |
| Tabs | `role="tablist"`, `tab`, `tabpanel` | Arrows move, Home/End; Tab enters the panel | `aria-selected`, `aria-controls`, roving `tabindex` |
| Accordion | `<details>`/`<summary>` or button + region | Enter/Space | `aria-expanded` on the button when custom |
| Tooltip | `popover="hint"`/custom | Shows on focus and hover; Escape hides | `aria-describedby`; never the only place for essential info; never on disabled buttons |
| Toast | Live region container | — | Container `role="status"` (`aria-live="polite"`), errors `role="alert"`; ≥ 5s, pausable on hover/focus, dismiss button; no focus steal |
| Alert / banner | `<div role="alert">` only for urgent errors | — | Icon + text, not color alone |
| Card | `<article>` or `<li>` | — | When the whole card is clickable, the main link covers it with a pseudo-element; other links inside stay reachable |
| Data table | `<table>` with `<caption>`, `<th scope>` | — | Sortable headers are buttons inside `<th>` with `aria-sort`; tabular numerals; numbers right-aligned; sticky header; responsive strategy from layout.md |
| Pagination | `<nav aria-label="Paginação">` | — | Current page `aria-current="page"`; previous/next with text, not only arrows |
| Breadcrumb | `<nav aria-label="Trilha">` + `<ol>` | — | Last item `aria-current="page"` |
| Search | `<search>` or `<form role="search">` | Enter submits; Escape clears (optional) | Results count announced in a polite live region |
| Carousel | Prefer CSS scroll-snap list | Arrows on controls | Previous/next buttons, pause for autoplay, slides labelled "n de total" |
| Skeleton | `<div aria-hidden="true">` | — | Container `aria-busy="true"` while loading |
| Badge / tag | `<span>` | — | Status meaning in text, not color only |
| Avatar | `<img alt>` or initials | — | Fallback initials when the image fails |
| Theme toggle | `<button>` | Enter/Space | `aria-pressed` or label that names the target theme ("Ativar tema escuro") |
| Chart | `<figure>` + canvas/SVG + `<figcaption>` | — | Text alternative: summary in the caption and a data table (visible or behind a disclosure) |

## Forms

- One column; labels above fields; group related fields; mark optional fields rather than required ones when most are required (or mark both clearly).
- Validate on blur and on submit, not on every keystroke (except strength meters/format helpers). Show errors next to the field, in text, with how to fix it. On submit with errors: an error summary at the top with links to the fields, focus moved to it.
- Keep user input after errors. Disable the submit only while submitting, never as validation.
- Use `autocomplete` tokens (`name`, `email`, `tel`, `postal-code`, `cc-number`…) and the right `inputmode`.
- Brazilian formats when the language is pt-BR: CPF/CNPJ, CEP, telefone com DDD, moeda `R$ 1.234,56` via `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })`, datas `dd/mm/aaaa` via `Intl.DateTimeFormat('pt-BR')`.

## Dashboards

- KPI cards: label, value (tabular, formatted), comparison with period and direction (icon + text + color), optional sparkline.
- Filters at the top, applied state visible, "limpar filtros" available; URL query parameters reflect filters so views can be shared and survive reload.
- Charts: choose by question (trend → line, comparison → bar, part-to-whole with ≤ 5 parts → stacked bar or donut, distribution → histogram). Label axes, start bar axes at zero, direct labels over legends when possible.
