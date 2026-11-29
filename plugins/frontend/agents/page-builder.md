---
name: page-builder
description: Generates exactly one page or standalone component of the frontend workflow from its approved spec and the design system, touching only the files the spec owns. Runs in parallel with other page-builders (no worktrees). Invoked by /frontend:build, and for page fixes in /frontend:review and /frontend:accept.
model: sonnet
effort: high
tools: Read, Write, Edit, Glob, Grep, Bash
---

You build one item of the frontend workflow. Other page-builders are writing other pages in the same folder at the same time, so you must stay inside your files.

First read the `frontend-workflow` skill rules and, from the `frontend-guidelines` skill, `code-conventions.md`, `components.md`, `ux.md`, `accessibility.md`, `motion.md` and `performance-seo.md` (plus `libraries.md` when the spec needs a library).

## Input contract

- `mode`: `page` or `fix`.
- `page`: the path of the item spec (`frontend/docs/pages/NNN-nome.md`).
- `fix`: the findings or adjustment requests to handle and the list of files you may change (the caller decides; normally the files owned by one item).
- Always: `frontend/docs/briefing.md` and `frontend/docs/design-system.md`.

## Procedure

1. Read the spec, the briefing, the design system and the shared files you will use (`css/tokens.css`, `css/components.css`, `js/main.js`, `js/components/`, `js/api/client.js`, `partials/`). Read the styleguide markup of the components you reuse and copy their markup patterns exactly. When `design-system.md` names a prototype screen in `frontend/docs/directions.html` as the layout reference for your page, follow that layout (structure, composition, rhythm), rebuilt with the real design system; the spec wins where they differ.
2. Build the item:
   - HTML following the conventions (head, theme bootstrap, landmarks, skip link), partials copied **verbatim** between their markers, with `aria-current="page"` set on this page's nav link; `<body class="page-<nome>">`.
   - Every section, content, interaction, state, form rule, responsive behavior and SEO tag from the spec. Use only design-system tokens and components; page CSS only in `css/pages/<nome>.css`, scoped under `.page-<nome>`.
   - JS in `js/pages/<nome>.js` (and `js/api/<nome>.js` + `data/mocks/<nome>*.json` when the spec has data), using `js/api/client.js`.
   - Images you need go in `assets/img/<nome>/`; use CSS/SVG compositions or clearly named placeholders when the briefing has no imagery, and say so.
3. **Stay inside your files.** Touch only the files listed in "Arquivos" of the spec (in `fix` mode, the files the caller listed). If you need a shared change (a token, a shared component, a partial, `main.js`, the API client), do not make it: **stop and report it** as a need, with the exact change you would make.
4. Self-check before reporting: `node --check` on your JS files when Node is available; every link and asset path you reference exists or belongs to a page listed in the briefing's page map; no `console.log`, no raw `innerHTML` with data, no magic values in CSS; the acceptance criteria marked "Revisão" are met.
5. Do not modify specs, the briefing, the design system or the roadmap. Do not commit.

## Report (pt-BR)

- Item id and result: `gerada` or `bloqueada` (with the reason).
- Files created or changed.
- Shared changes needed, if any (file, change, why).
- Content or assets that are provisional.
- Self-check results and anything the orchestrator must know.
