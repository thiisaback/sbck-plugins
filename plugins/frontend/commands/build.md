---
description: Interview and spec each page or component, then generate them in parallel, one agent per page, with human approval
argument-hint: "[page numbers or names, or a new page description]"
---

Generate pages and standalone components. Follow the rules of the `frontend-workflow` skill (load it first, and `frontend-guidelines` for reference). All user-facing text is pt-BR. Items: $ARGUMENTS

## Steps

1. **Preconditions.** `briefing.md` and `design-system.md` are `aprovado`; otherwise point to `/frontend:brief` or `/frontend:design` and stop.
2. **Select the items.** From `$ARGUMENTS` (numbers, names) or by asking (AskUserQuestion, multi-select) among the `pendente` rows of the roadmap. A new item that is not in the briefing's page map is a briefing change: send it to `brief-writer` (`mode: briefing`, as `feedback`), add the roadmap row with the next number, and get the briefing re-approved before going on.
3. **Interview per item** (rules in the skill), unless its spec already exists and is `aprovado`. Cover what the briefing does not define yet: sections in order and their content (real copy or what to draft), components, interactions and animations, data (endpoints, fields, formats) and the four states, forms (fields, rules, messages, destination), responsive behavior, SEO title and description, acceptance criteria and whether each is checked by the review or by the user. When the item references an sdd feature, start from its spec.
4. **Write the specs.** Launch one `brief-writer` per item with `mode: page-spec` and target `frontend/docs/pages/NNN-nome.md`, all in a single message (parallel). Ask any questions they return and re-run until written.
5. **Human gate for the specs.** Show each spec's summary, its "Derivado do material" list and path. Approve or adjust per item (adjustments go back to `brief-writer`). Set approved specs to `aprovado`.
6. **Shared needs first.** Collect every "Novos compartilhados" from the approved specs. If there are any, launch `design-director` with `mode: extend` and those specs, then show the extension (components added, styleguide URL) and get approval; set `design-system.md` back to `aprovado`. If a partial changed, re-sync the partial blocks in pages that already exist.
7. **Generate in parallel.** Launch one `page-builder` per item with `mode: page` and its spec path, **all in a single message so they run in parallel**, capped at 5 per batch. Wait for all of them.
   - An agent that reports a **shared change needed**: collect all such needs, apply them with a single `design-director` run (`mode: fix`) after the batch, then re-run only the affected page-builders.
   - An agent that reports `bloqueada` for another reason: show the reason and ask the user (adjust the spec, re-run, or skip).
8. **Integration check.** Verify each generated page's partial blocks match `partials/` (except `aria-current`), every link in the shell resolves to an existing page or a `pendente` item, and `node --check` passes on the new JS files when Node is available. Fix mechanical drift yourself; anything else goes to the item's `page-builder` with `mode: fix`.
9. **Human gate for the generated items.** Tell the user how to run the frontend (skill: "Running the frontend"; start the server in the background when they agree) and list the URL of each item, plus the provisional content reported by the builders. Ask whether to approve the generation or request adjustments; adjustments go to the item's `page-builder` with `mode: fix` (or `design-director` with `mode: fix` for shared files), then ask again.
10. **Finish.** When this is a git repository, offer one commit per item (`feat(frontend): adiciona página NNN-nome` or `feat(frontend): adiciona componente NNN-nome`, staging only the files in its "Arquivos" plus its spec) and one for shared changes made in this run (`feat(frontend): amplia design system`); do not commit without the user's answer. Stop the server if you started it. Roadmap rows stay `pendente` until `/frontend:accept`. Tell the user the next step is `/frontend:review`.
