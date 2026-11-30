---
description: Interview the user about the project and write the global .sdd/spec.md, with human approval
argument-hint: "[optional project context]"
---

Start the SDD for this project: interview, write the global spec, get it approved. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Extra context from the user: $ARGUMENTS

## Steps

1. **Check existing state.** If `.sdd/spec.md` exists, do not overwrite it. Ask (AskUserQuestion) whether to review and adjust it, recreate it from a new interview (require explicit confirmation), or cancel. Reviewing means jumping to step 6 with the current content.
2. **Create the structure** if missing: `.sdd/features/`, `.sdd/archive/` (add a `.gitkeep` in each) and `.sdd/README.md` from `${CLAUDE_PLUGIN_ROOT}/templates/readme.md`.
3. **Inspect the project.** If there is existing code, read the manifests, README, CLAUDE.md, folder structure, lint/test/CI configs and recent git history. Summarize what you found (stack, structure, conventions, tests) and use it as the starting point of the interview; confirm it with the user instead of asking what you already know. For an empty project skip this.
4. **Interview** the user (rules in the skill). Cover, adapting to what you already know:
   - the problem and its context, with baseline data (current numbers, history); goals; users and their roles;
   - success metrics: for each, the current value, the target, the deadline and how it will be measured (data source or tracking event);
   - the proposed solution in product terms, and what is out of scope;
   - dependencies (for example tracking events that do not exist yet);
   - stack, architecture, data and hosting; integrations and constraints;
   - conventions: code style, tests, security, documentation;
   - non-functional requirements; glossary of domain terms.
5. **Write the draft.** Delegate to the `spec-writer` agent with `mode: global-spec`, target `.sdd/spec.md`, your interview notes and codebase findings. If it returns questions instead of a document, ask them to the user (AskUserQuestion) and re-run it with the answers, repeating until the file is written. Never reach the gate with an unresolved doubt.
6. **Human gate.** Show a short summary, the "Derivado do material" list returned by `spec-writer` (what it inferred beyond the interview), and the path. Announce in the chat that the spec was created and ask the user to review it and reply whether they approve or what to adjust, as described in "Human gates" of the skill (no AskUserQuestion dialog; the reply may also say whether to commit). On adjustments, send the feedback to `spec-writer`, show the result and ask again, until approved.
7. **On approval:** set `**Status:** aprovado` in `.sdd/spec.md`. If the user chose to commit, commit the `.sdd/` structure (`docs(sdd): adiciona spec global do projeto`, following the commit rules, with no co-author lines); never commit without that answer.
8. **Next step: run it yourself.** Immediately invoke `/sdd:feature` through the Skill tool (skill `sdd:feature`, no args; it asks which feature to define first). Do not ask the user to type it.
