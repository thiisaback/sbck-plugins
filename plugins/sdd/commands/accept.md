---
description: Human validation of a finished feature, handling of requested adjustments, and archiving
argument-hint: "[feature number or name]"
---

Close a feature: human validation, adjustments, archive. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature: $ARGUMENTS

## Steps

1. **Resolve the feature** and check out its branch `feat/NNN-nome`. **Precondition:** `/sdd:verify` was completed (no open `bloqueante`/`alta` findings). If unsure, ask the user whether to proceed anyway.
2. **Present the delivery:** what was built (by requirement), how to see it working (commands, URLs, steps), the acceptance criteria and their verification result, remaining low-severity findings, the criteria still pending external verification (**Externa**), and the commits on `feat/NNN-nome`.
3. **Ask for validation** (AskUserQuestion): approve, or request adjustments.
4. **Adjustments.** For each requested change, classify its size:
   - **Small** (tweaks, copy, small fixes, local behavior change that does not alter the specified requirements): implement it right away, either with an `implementer` agent on a branch `sdd/NNN-ajuste-N` (launch it with `isolation: "worktree"` and pass the branch name; merge the branch into `feat/NNN-nome` with `chore(sdd): mescla ajuste na branch da feature`, then remove the worktree and the branch), or directly on the feature branch when the change is trivial. Use a semantic pt-BR commit with no co-author lines. Do not change spec, plan or tasks, and do not create new tasks. Re-run the tests.
   - **Large** (new or changed requirements, new components, changes to contracts or data model, anything that invalidates the spec, plan or tasks): do not decide alone. Ask the user whether to **(a) make the change now** or **(b) leave it for a future feature**.
     - (a): update the feature's spec via `spec-writer`, then plan and tasks via `plan-writer` (passing the change as `feedback` to each), run the gates again for the changed documents, then implement only the delta via the `/sdd:implement` procedure and re-run `/sdd:verify` for what changed.
     - (b): add a new row to `.sdd/README.md` with the next number, a name, a one-line summary and status `pendente`. Do not create its folder (that happens in `/sdd:feature`).
   After the adjustments, re-run the tests, launch `docs-reviewer` for what changed (apply its objective fixes, commit as `docs(...)`), and go back to step 3.
5. **On approval:**
   - Move the folder: `git mv .sdd/features/NNN-nome .sdd/archive/NNN-nome` (plain `mv` if untracked).
   - Set the row in `.sdd/README.md` to `concluída`.
   - Commit: `docs(sdd): arquiva feature NNN` (semantic, pt-BR, no co-author lines).
   - Make sure no worktree or `sdd/NNN-*` branch of the feature is left.
6. **Finish.** Ask what to do with the branch `feat/NNN-nome`: open a PR, merge into the base branch (`git config branch.feat/NNN-nome.sdd-base`), or leave it. Do none of these without an explicit answer. PR descriptions must not mention Claude/AI. Suggest `/sdd:feature` for the next pending item of the roadmap.
