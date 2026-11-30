---
description: Interview the user about a new feature and write its spec.md, with human approval
argument-hint: "[NNN-]<feature name or short description>"
---

Define a new feature: interview, write its spec, get it approved. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature description from the user: $ARGUMENTS

## Steps

1. **Preconditions.** `.sdd/spec.md` must exist and be `aprovado`. If not, tell the user to run `/sdd:init` and stop.
2. **Identify the feature (provisionally).** Create nothing yet: number and name are only confirmed after the interview.
   - The argument may be a name with an optional number (`002-orcamento-base`, or just `orcamento-base`) or a free description. Treat a leading `NNN-` as the suggested number and the rest as the suggested `nome`. If the suggested number is already used (roadmap, `features/` or `archive/`), tell the user and compute the next free one instead.
   - With no argument, ask the user (AskUserQuestion) what the feature is; offer the `pendente` roadmap rows, if any, as options.
   - If the user mentions an existing `pendente` row of the roadmap without a folder (for example one deferred in `/sdd:accept`), reuse its number.
   - Without a suggested number, compute the next one (see the skill).
3. **Read the context:** the global spec, the roadmap, the existing code the feature will touch, and specs of related features (including `archive/`).
4. **Interview** the user about the feature (rules in the skill). Cover: the problem and who is affected, with baseline data when it exists; the goal and its success metrics (current value, target, deadline, how to measure, and whether a tracking event must be implemented); the proposed solution; the expected behavior and main flows; edge cases and error handling; data involved; non-functional needs; which functional requirements are Must and which are Should; what is explicitly out of scope; dependencies on other features; how the user will know it is done (acceptance), and for each acceptance criterion whether a test can check it or it depends on something outside the code (a CI run, a human review), and in that case how and by whom. Do not re-ask what the global spec already defines.
5. **Confirm number and name.** Now that the scope is clear, propose the final number and `nome` (the suggested one, or a better one if the interview showed that the name no longer fits) and ask the user (AskUserQuestion) to keep it or change it. Then create `.sdd/features/NNN-nome/` and add or update the row in `.sdd/README.md`: number, name, a one-line summary (fill after the spec is written), status `pendente`.
6. **Write the draft.** Delegate to `spec-writer` with `mode: feature-spec`, target `.sdd/features/NNN-nome/spec.md`, the interview notes, and the paths of the global spec and related specs. If it returns questions instead of a document, ask them to the user (AskUserQuestion) and re-run it with the answers, repeating until the file is written. Never reach the gate with an unresolved doubt.
7. **Human gate.** Show a short summary, the "Derivado do material" list returned by `spec-writer` (what it inferred beyond the interview), and the path. Announce in the chat that the spec was created and ask the user to review it and reply whether they approve or what to adjust, as described in "Human gates" of the skill (no AskUserQuestion dialog; the reply may also say whether to commit). On adjustments, send the feedback to `spec-writer` and ask again, until approved.
8. **On approval:** set the spec status to `aprovado` and fill the one-line summary in `.sdd/README.md`. If the user chose to commit, commit the feature spec and the roadmap row (`docs(sdd): adiciona spec da feature NNN`, following the commit rules, with no co-author lines); never commit without that answer.
9. **Next step: run it yourself.** Immediately invoke `/sdd:plan NNN` through the Skill tool (skill `sdd:plan`, args `NNN`); do not ask the user to type it.
