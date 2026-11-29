---
description: Propose three visual directions side by side, let the user choose, and build the design system and styleguide, with human approval
argument-hint: "[optional notes about the visual direction]"
---

Define the visual direction and build the design system. Follow the rules of the `frontend-workflow` skill (load it first, and `frontend-guidelines` for reference). All user-facing text is pt-BR. Notes from the user: $ARGUMENTS

## Steps

1. **Preconditions.** `frontend/docs/briefing.md` exists and is `aprovado`; otherwise point to `/frontend:brief` and stop. If `frontend/docs/design-system.md` already exists, ask whether to revise it (jump to step 5 with `mode: revise`), restart the directions (require explicit confirmation, it will overwrite the shared files), or cancel.
2. **Existing design system?** If the briefing records one ("Design system existente"), skip the directions: launch `design-director` with `mode: from-existing` and the path, then go to step 5.
3. **Directions.** Launch `design-director` with `mode: directions`, the briefing and any notes (including `$ARGUMENTS`). Then show the user the 3-line summary of each direction and how to open the comparison:
   - start a static server for `frontend/` in the background when the user agrees (`npx serve frontend` or `python -m http.server 8000 -d frontend`), or give them the command;
   - URL: `http://localhost:<porta>/docs/directions.html`.
4. **Choice** (AskUserQuestion): direction A, B or C, a combination (ask which parts from which), or new directions with feedback (re-run step 3 with the feedback via `mode: revise`). Ask any follow-up needed so the choice is unambiguous (for example, which accent color when combining).
5. **Build the design system.** Launch `design-director` with `mode: design-system` (or `revise` with the feedback), the chosen direction and the user's notes. If it returns questions, ask them and re-run it with the answers.
6. **Human gate.** Show the main decisions (palette, typography, motion personality, components, shell), the contrast results, the list of shared files, and the styleguide URL `http://localhost:<porta>/docs/styleguide.html`. Ask whether to approve or adjust; on adjustments, re-run `design-director` with `mode: revise` and the feedback, show the result, ask again, until approved.
7. **On approval:** set `**Status:** aprovado` in `design-system.md`. Stop the server if you started it. When this is a git repository, offer to commit the design system (`feat(frontend): adiciona design system`, staging `frontend/css/`, `frontend/js/`, `frontend/partials/`, `frontend/docs/design-system.md`, `frontend/docs/styleguide.html` and `frontend/docs/directions.html`); do not commit without the user's answer. Tell the user the next step is `/frontend:build`.
