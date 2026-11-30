---
description: Human validation of a finished feature, handling of requested adjustments, and archiving
argument-hint: "[feature number or name]"
---

Close a feature: human validation, adjustments, archive. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature: $ARGUMENTS

## Steps

1. **Resolve the feature** and check out its branch `feat/NNN-nome`. **Precondition:** `/sdd:verify` was completed (no open `bloqueante`/`alta` findings). If unsure, ask the user whether to proceed anyway.
2. **Present the delivery, briefly.** Open with a short summary (about 5 lines, plain language) of what was developed: the user-visible result, not the task list. Then, in a compact list: the acceptance criteria and their verification result, remaining low-severity findings, the criteria still pending external verification (**Externa**), and the number of commits on `feat/NNN-nome`.
3. **Ask for validation** (AskUserQuestion). Options: approve, request adjustments and, **when the feature can be run** (it has a UI, API, CLI or any runnable entry point; skip it for libraries, docs-only or config-only changes), **run it locally to see it**.
   - On "run locally": find the run command (global spec, README, `package.json` scripts, Makefile; if a `run` skill is available, use it), start it in the background, and tell the user the URL or how to use it. If a prerequisite is missing (dependencies, env vars, database), say what and ask before installing or creating anything. Keep it running while the user tries it, then ask this question again; stop the process before moving on to adjustments or approval.
   - Suggest that the user lists **all** the adjustments at once, after trying the feature, instead of one at a time.
4. **Adjustments, in one batch.** Handle everything the user asked for in a single pass, not one request at a time: classify all of them first, then run the whole batch, then re-run the checks once. Classify each request by size:
   - **Trivial** (copy, labels, spacing, colors, a constant, a one-line fix; at most about 3 files; no change to contracts, data model or specified behavior; no new test setup): do it yourself, right now, directly on `feat/NNN-nome`. You already hold the context of the delivery, so launching an agent only adds a cold start (it rereads the specs and the plan), a worktree, a branch and a merge. No agent, no worktree, no branch. One semantic pt-BR commit per adjustment (or one for adjustments that touch the same lines), no co-author lines and no `Task:` line.
   - **Small** (a local behavior change or a fix beyond trivial that does not alter the specified requirements): implement it with an `implementer` agent on a branch `sdd/NNN-ajuste-N` (launch it with `isolation: "worktree"` and pass the branch name, the request and the files involved; merge the branch into `feat/NNN-nome` with `chore(sdd): mescla ajuste na branch da feature`, then remove the worktree and the branch). Launch all the small adjustments of the batch in one message so they run in parallel, when their files are disjoint; serialize those that share files. Commits are semantic pt-BR with no co-author lines.
   - For trivial and small adjustments, do not change spec, plan or tasks, and do not create new tasks.
   - **Large** (new or changed requirements, new components, changes to contracts or data model, anything that invalidates the spec, plan or tasks): do not decide alone. Ask the user once, listing all the large items, whether each one is **(a) done now** or **(b) left for a future feature**.
     - (a): update the feature's spec via `spec-writer`, then plan and tasks via `plan-writer` (passing the changes as `feedback` to each), run the gates again for the changed documents, then implement only the delta via the `/sdd:implement` procedure and re-verify only what the delta needs: `test-runner` and `standards-reviewer` on the delta, `spec-conformance-reviewer` when requirements changed, and `security-reviewer` only when the delta touches authentication, authorization, user input, data access, secrets or dependencies. Give each verifier the delta diff, not the whole feature.
     - (b): add a new row to `.sdd/README.md` with the next number, a name, a one-line summary and status `pendente`. Do not create its folder (that happens in `/sdd:feature`).
   After the batch, run only the tests that cover the files that changed (the whole suite when the project cannot select tests) and fix what broke. Do not launch `docs-reviewer` here; it runs once, in step 5. Then go back to step 3.
5. **On approval:**
   - Run the whole test suite once, and launch `docs-reviewer` once when adjustments were made and they touched documented behavior (commands, endpoints, settings, behavior described in the spec or README), giving it only the diff since the last documentation review. Apply its objective fixes and commit them as `docs(...)`. If the tests fail, fix them and go back to step 3.
   - Move the folder: `git mv .sdd/features/NNN-nome .sdd/archive/NNN-nome` (plain `mv` if untracked).
   - Set the row in `.sdd/README.md` to `concluída`.
   - Commit: `docs(sdd): arquiva feature NNN` (semantic, pt-BR, no co-author lines).
   - Make sure no worktree or `sdd/NNN-*` branch of the feature is left.
6. **Finish.** Ask what to do with the branch `feat/NNN-nome`: open a PR, merge into the base branch (`git config branch.feat/NNN-nome.sdd-base`), or leave it. Do none of these without an explicit answer. PR descriptions must not mention Claude/AI. Suggest `/sdd:feature` for the next pending item of the roadmap.
