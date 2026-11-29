---
description: Interview the user about the product, audience, pages, content, data and brand, and write the frontend briefing, with human approval
argument-hint: "[optional project context]"
---

Start the frontend workflow: interview, write the briefing, get it approved. Follow the rules of the `frontend-workflow` skill (load it first, and `frontend-guidelines` for reference). All user-facing text is pt-BR. Extra context from the user: $ARGUMENTS

## Steps

1. **Check existing state.** If `frontend/docs/briefing.md` exists, do not overwrite it. Ask (AskUserQuestion) whether to review and adjust it, recreate it from a new interview (require explicit confirmation), or cancel. Reviewing means jumping to step 6 with the current content.
2. **Create the structure** if missing: `frontend/`, `frontend/docs/`, `frontend/docs/pages/` (with a `.gitkeep`) and `frontend/docs/README.md` from `${CLAUDE_PLUGIN_ROOT}/templates/readme.md`.
3. **Inspect the project.** Read `.sdd/spec.md` and related sdd features when they exist; existing frontend code, CSS custom properties, design tokens or style files; brand assets (logos, images, fonts); `package.json`, README and CLAUDE.md. Summarize what you found and confirm it with the user instead of asking it again.
4. **Interview** the user (rules in the skill). Cover, adapting to what you already know:
   - product, problem, goals and success metrics (current value, target, deadline, how to measure; never invent them);
   - audience profiles, context of use and main device;
   - frontend type(s): landing page, site, dashboard, CRUD app, standalone components;
   - page map (each page or component: purpose, how users reach it, which one is the home) and main flows step by step; navigation structure;
   - content: what exists, what the plugin must write, tone of voice, interface language (default pt-BR);
   - brand: colors, logo, fonts, personality adjectives, references (ask for URLs or images and what they like in each), what to avoid, existing design system to follow, default theme;
   - data: real API (base URL, auth, endpoints, response format) or mocks for now; other integrations (form destinations, maps, video);
   - target devices and browsers; indexing (domain if known) and analytics;
   - accessibility needs beyond WCAG 2.2 AA; libraries required or forbidden beyond the approved list; what is out of scope.
   Read every reference image the user gives and fetch reference URLs when a fetch tool is available; record what you extracted (palette, type, layout, mood) as notes.
5. **Write the draft.** Delegate to `brief-writer` with `mode: briefing`, target `frontend/docs/briefing.md`, your interview notes, reference notes and project findings. If it returns questions, ask them (AskUserQuestion) and re-run it with the answers until the file is written. Then add one row per page map item to the roadmap in `frontend/docs/README.md` (number, name, type, one-line summary, `pendente`) and fill the project name.
6. **Human gate.** Show a short summary, the page map, the "Derivado do material" list returned by `brief-writer`, and the path. Ask whether to approve or adjust; on adjustments, send the feedback to `brief-writer` (and update the roadmap rows if the page map changed), show the result and ask again, until approved.
7. **On approval:** set `**Status:** aprovado` in the briefing. When this is a git repository, offer to commit `frontend/docs/` (`docs(frontend): adiciona briefing do frontend`, following the commit rules, no co-author lines); do not commit without the user's answer. Tell the user the next step is `/frontend:design`.
