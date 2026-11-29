---
description: Human validation of the generated pages in the browser, handling of requested adjustments, and closing of the items in the roadmap
argument-hint: "[page numbers or names]"
---

Close reviewed items: human validation in the browser, adjustments, roadmap. Follow the rules of the `frontend-workflow` skill (load it first). All user-facing text is pt-BR. Items: $ARGUMENTS

## Steps

1. **Resolve the items** (as in `/frontend:review`). **Precondition:** `/frontend:review` finished for them with no open `bloqueante` or `alta` finding. If unsure, ask the user whether to proceed anyway.
2. **Present the delivery.** Start a static server for `frontend/` in the background when the user agrees (or give the command). For each item: its URL, what was built (by spec section), the acceptance criteria marked "Humana" with what to check and how (widths to try, flows to follow, keyboard and theme toggle), the remaining low-severity findings, and the provisional content still in place.
3. **Ask for validation** (AskUserQuestion, per item when there are several): approve, or request adjustments.
4. **Adjustments.** Classify each request:
   - **Small** (copy, spacing, colors within the design system, local interaction tweaks, fixes that do not change the spec): apply right away with the item's `page-builder` in `mode: fix` (or `design-director` in `mode: fix` for shared files, never in parallel with page fixes), or directly when trivial. Do not change the spec.
   - **Large** (new sections, new pages, new flows, new shared components, a different visual direction, changes to data or forms): do not decide alone. Ask whether to **(a) change it now** or **(b) leave it for later**.
     - (a): update the documents first (page spec via `brief-writer`; briefing via `brief-writer`; design system via `design-director` in `mode: revise`), run their gates again, then regenerate only the delta (`/frontend:build` procedure from step 6) and re-run `/frontend:review` for what changed.
     - (b): add a new roadmap row with the next number, a name, type, a one-line summary and `pendente` (and add it to the briefing's page map through `brief-writer` when it is a new page). Do not create its spec now.
   After adjustments, go back to step 2 for the changed items.
5. **On approval:** set each approved item to `concluída` in `frontend/docs/README.md`. When this is a git repository, offer to commit the adjustments (`fix(frontend): ...` or `style(frontend): ...`) and the roadmap (`docs(frontend): conclui itens NNN, MMM`); do not commit without the user's answer. Stop the server if you started it.
6. **Finish.** List the `pendente` items left in the roadmap and suggest `/frontend:build` for the next ones. Never push or open a pull request without an explicit request; pull request descriptions must not mention Claude/AI.
