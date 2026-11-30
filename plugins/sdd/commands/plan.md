---
description: Write plan.md and tasks.md for a feature, designed for parallel execution by multiple agents, with human approval
argument-hint: "[feature number or name]"
---

Plan a feature: write `plan.md` and `tasks.md` and get both approved. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature: $ARGUMENTS

## Steps

1. **Resolve the feature** from the argument. With no argument, use the only feature in `.sdd/features/` whose spec is `aprovado` and that has no approved plan; if there are several, ask which.
2. **Preconditions.** The global spec and the feature spec must be `aprovado`. Otherwise stop and point to `/sdd:init` or `/sdd:feature`. If a `plan.md`/`tasks.md` already exists, ask whether to revise it or rewrite it.
3. **Plan.** Delegate to `plan-writer` with `mode: plan`, target `.sdd/features/NNN-nome/plan.md`, and the paths of the global spec and feature spec. The plan must be designed for parallel execution by multiple AI agents (shared contracts first, independent components, waves). If the writer returns questions instead of a document, ask them to the user (AskUserQuestion) and re-run it with the answers, until it writes the file:
   - Questions tagged `[spec]` concern observable behavior the approved feature spec does not define. After the user answers, send the answer as `feedback` to `spec-writer` to amend the feature spec, set that spec back to `rascunho`, show what changed and get it approved again (same chat gate as `/sdd:feature`) before re-running `plan-writer`.
   - Other questions only need the answer passed back to `plan-writer`.
   Apply the same rule to the tasks in step 4.
4. **Tasks.** Delegate to `plan-writer` with `mode: tasks`, target `.sdd/features/NNN-nome/tasks.md`, using the freshly written plan. The tasks must maximize parallelism (waves, dependencies, disjoint files per task) without creating trivial tasks.
5. **Consistency check** before showing anything: every requirement and acceptance criterion is covered by a task (**Externa** criteria by the task that delivers the means of verification); tasks in the same wave share no files; dependencies only point to earlier waves; no cycles; "Pré-requisitos de ambiente" in the plan is filled; every observable behavior described in the plan and tasks (messages, exit codes, formats, defaults) traces to a requirement or acceptance criterion of the spec. Send problems back to `plan-writer`; behavior that does not trace to the spec should have been a question, so treat it as one.
6. **Human gate (both documents).** Show: the approach in a few lines, the wave table (number of tasks per wave and the parallelism you get), the environment prerequisites, and both paths. Announce in the chat that the plan and the tasks were created and ask the user to review both and reply whether they approve or what to adjust, as described in "Human gates" of the skill (no AskUserQuestion dialog; the reply may also say whether to commit). On adjustments, send the feedback to `plan-writer` (changing the plan implies re-deriving the affected tasks) and ask again, until approved.
7. **On approval:** set both documents to `**Status:** aprovado`. If the user chose to commit, commit `plan.md` and `tasks.md` (`docs(sdd): adiciona plano e tasks da feature NNN`, following the commit rules, with no co-author lines); never commit without that answer.
8. **Next step: run it yourself.** Immediately invoke `/sdd:implement NNN` through the Skill tool (skill `sdd:implement`, args `NNN`); do not ask the user to type it.
