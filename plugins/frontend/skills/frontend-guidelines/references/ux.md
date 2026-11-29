# UX practices

## Information architecture and flows

- Every page in the map answers: who arrives here, from where, what they want, what the next step is.
- Navigation reflects users' mental model, not the org chart. Primary nav ≤ 7 items; group the rest.
- Each primary flow (sign up, buy, create record, find information) is listed in the briefing with its steps; the review checks the flow can be completed with the generated pages and links, with no dead ends.
- Users always know where they are (current nav state, page title, breadcrumbs in deep hierarchies) and how to go back.

## Nielsen's heuristics, applied

| Heuristic | What to check in generated pages |
|---|---|
| Visibility of system status | Loading states, progress in multi-step flows, feedback after every action (toast, inline message, state change) within 100ms |
| Match with the real world | Domain vocabulary from the briefing, local formats (currency, dates), familiar icons with labels |
| User control and freedom | Cancel/close everywhere, undo for destructive actions when feasible, Escape closes overlays, back button works (state in URL where it matters) |
| Consistency and standards | Same component for the same job; same wording for the same action; platform conventions (logo → home, underlined links) |
| Error prevention | Confirmation for destructive actions naming the object ("Excluir o pedido #123?"), constraints in inputs, sensible defaults |
| Recognition rather than recall | Visible options, recent items, filters showing applied values, examples in hints |
| Flexibility and efficiency | Shortcuts for frequent actions in apps, bulk actions in tables, search where lists are long |
| Aesthetic and minimalist design | Each element earns its place; one primary action per view; progressive disclosure for advanced options |
| Help users recover from errors | Errors in plain language: what happened, why, how to fix; never codes alone |
| Help and documentation | Contextual help (hints, empty-state guidance) before separate docs |

## States (mandatory for data-driven views)

| State | Content |
|---|---|
| Loading | Skeleton shaped like the content (> 300ms), or inline spinner for small actions; `aria-busy` |
| Empty (first use) | What this area is for + the action that fills it ("Nenhum cliente ainda. Cadastre o primeiro.") |
| Empty (no results) | Says the filter/search produced nothing, shows the query, offers to clear filters |
| Error | What failed in plain words, retry button, preserved context; partial failures do not blank the whole page |
| Success | Confirmation of what changed, link to the result when relevant |
| Partial / stale | Indicates outdated data and when it was last updated |

## Content and microcopy

- Headlines say the benefit, not the feature. Body copy scannable: short paragraphs, lists, bold for key terms only.
- Buttons are verbs naming the result ("Criar conta", "Salvar alterações"), never "OK"/"Clique aqui". Links describe the destination.
- Same term for the same concept everywhere (glossary in the briefing when there is one).
- Tone from the briefing; errors are never blaming ("Não encontramos esse e-mail" instead of "E-mail inválido").
- Real or realistic content in generated pages. Placeholder copy is allowed only when the briefing says the content does not exist yet, and then it is plausible, marked in the page spec, never "lorem ipsum".

## Landing pages

- Above the fold: clear value proposition (headline + one supporting line), primary CTA, visual proof (product, outcome).
- Typical sequence: hero → social proof → problem/benefits → how it works → features → testimonials/cases → pricing (if any) → FAQ → final CTA → footer. Adapt to the briefing; do not pad.
- One primary CTA repeated; secondary CTA visually subordinate. Forms ask only for what is needed now.

## Apps and CRUD

- List → detail → edit flows; create from the list; after create/edit, return to where the user came from with confirmation.
- Tables with search, sort, filters, pagination or virtual limits; bulk actions when the briefing implies volume.
- Destructive actions are secondary styled, confirmed, and offer undo when feasible.
- Unsaved-changes warning on leaving a dirty form.

## Responsiveness as UX

Mobile is not desktop squeezed: prioritize content per breakpoint, keep primary actions reachable (thumb zone for mobile apps), avoid hover-dependent disclosure, and keep forms short on mobile.
