---
description: Implement a feature's tasks in parallel, one agent and one git worktree per task, one commit per task
argument-hint: "[feature number or name]"
---

Implement the approved tasks of a feature. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature: $ARGUMENTS

## Steps

1. **Resolve the feature** (as in `/sdd:plan`). **Preconditions:** spec, plan and tasks are all `aprovado`, and this is a git repository. Otherwise stop and point to the missing step.
2. **Prepare git.** Never discard changes. Create or switch to the feature branch `feat/NNN-nome` from the current base branch (if it already exists, continue from it). When creating it, record the base with `git config branch.feat/NNN-nome.sdd-base <base-branch>`; `/sdd:verify` and `/sdd:accept` read it back. Task worktrees start from the committed state, so everything under `.sdd/` (specs, plan, tasks, roadmap) must be committed before wave 0: if `.sdd/` has uncommitted changes, ask the user to approve one commit `docs(sdd): registra specs, plano e tasks da feature NNN` on the feature branch. Then check that the rest of the working tree is clean; if not, ask the user how to proceed. Skip tasks already `concluído`; treat `bloqueado` as pending, after showing the recorded reason and asking whether it is resolved. (Files written by older versions use `[x] concluída`, `[!] bloqueada` and `[ ] pendente`: read them as the same statuses and rewrite them to the new words when you next update the file.)
3. **Check prerequisites.** Read "Pré-requisitos de ambiente" in `plan.md` and run each verification command. If a tool is missing, tell the user and ask whether to install it (never install anything globally without an answer; suggest an isolated environment) or to proceed without it. Do not start wave 0 until every missing tool is resolved.
4. **Read `tasks.md`** and build the execution order from the waves and dependencies. Validate that same-wave tasks share no files; if they do, serialize those tasks.
5. **Run each wave:**
   - Launch one `implementer` agent per pending task of the wave, **all in a single message so they run in parallel**, each with `isolation: "worktree"`. Cap concurrency at 5; run the rest in the next batch of the same wave. Pass each agent the feature folder, its task id and the branch name `sdd/NNN-TXX`.
   - Wait for all agents. For each one that finished, merge its branch `sdd/NNN-TXX` (confirm the name in the agent's report) into `feat/NNN-nome`, with `--no-ff`, the message `chore(sdd): mescla task NNN-TXX na branch da feature` and `Task: NNN-TXX` in the body. Resolve trivial conflicts; if a conflict is not trivial, stop and ask the user.
   - After merging the wave, run the project's tests/build if available to detect integration breakage before the next wave. Fix breakage by launching a focused `implementer` fix, with `isolation: "worktree"` and the branch name `sdd/NNN-fix-N` (commit `fix(...)`, merged with `chore(sdd): mescla correção na branch da feature`), or ask the user.
   - Update `tasks.md` and commit it (`docs(sdd): atualiza status das tasks da onda N`): set the status of each task in both places, always together: the Status column of the "Tasks" table and the `Status` row of the task's table under "Detalhamento". Completed tasks become `concluído`; a task reported `bloqueado` becomes `bloqueado`, and its table under "Detalhamento" gets a `Bloqueio` row (with the reason) right after the `Status` row. When a blocked task is later completed, remove its `Bloqueio` row. Keep the table format: one line per row, `<br>` for line breaks inside a cell.
   - A task reported `bloqueado`: do not continue with its dependents (they stay `pendente`). Show the reason and ask the user what to do (adjust the task, re-run, or skip).
6. **Clean up:** remove the agents' worktrees and delete the merged `sdd/NNN-*` branches.
7. **Report** in pt-BR, briefly: tasks done per wave, blocked tasks, branch name, test status.
8. **Next step: run it yourself.** When every task is `concluído`, immediately invoke `/sdd:verify NNN` through the Skill tool (skill `sdd:verify`, args `NNN`); do not ask the user to type it. If any task is `bloqueado` or pending, or the tests are failing and unresolved, do not chain: say what is missing and stop.

## Commit rules

One commit per task, semantic, pt-BR description, `Task: NNN-TXX` in the body, **no `Co-Authored-By` and no mention of Claude/AI**. Bookkeeping commits (`docs(sdd)`) have no `Task:` line; fix commits carry the `Task:` of the task they correct, when there is one. Never push and never open a PR.
