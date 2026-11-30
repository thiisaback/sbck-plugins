---
name: sdd-workflow
description: Shared rules for the spec-driven development (SDD) workflow - .sdd/ layout, document status, numbering, language, commit conventions and human gates. Load when working with .sdd/, or when running any /sdd:* command or sdd agent.
---

# SDD workflow rules

These rules are shared by every `/sdd:*` command and every sdd agent. Follow them exactly.

## Language

- This plugin's prompts are in English. **Everything produced for the user is in pt-BR**: interview questions, documents, reports, gate messages, commit messages.
- Keep technical identifiers (file names, folder names, commit types, code identifiers) as specified here.

## Layout (in the user's project root)

```
.sdd/
├── README.md              # roadmap table
├── spec.md                # global spec
├── features/NNN-nome/     # spec.md, plan.md, tasks.md
└── archive/NNN-nome/      # accepted features
```

- Templates live in `${CLAUDE_PLUGIN_ROOT}/templates/`.
- If `${CLAUDE_PLUGIN_ROOT}` is not expanded, locate the templates with Glob (`**/sdd/templates/*.md`).

## Numbering and names

- Feature id `NNN` is a 3-digit sequential number, never reused. Next number = highest number found in the README table, `features/` and `archive/`, plus one.
- `nome`: the feature name in lowercase, no accents, words separated by hyphens (e.g. `cadastro-de-clientes`).
- Feature folder: `NNN-nome`. Feature branch: `feat/NNN-nome`. Task id: `NNN-TXX` (e.g. `002-T04`). Task branch: `sdd/NNN-TXX`; fix and adjustment branches: `sdd/NNN-fix-N` and `sdd/NNN-ajuste-N`, where `N` is the next number not yet used for that feature (always under `sdd/`, never nested under the feature branch name, git refs would collide).

## Document status

Every spec, plan and tasks document starts with a header line `**Status:** rascunho` or `**Status:** aprovado`.

- A document is `rascunho` until the human approves it at a gate. Only the command that ran the gate flips it to `aprovado`, and only after an explicit approval.
- Any substantive revision of an approved document sets it back to `rascunho` until re-approved.

## README roadmap

`.sdd/README.md` has one table with columns: `Nº | Feature | Resumo | Status`. Status is exactly `pendente` or `concluída`. Features in progress stay `pendente`. Keep rows ordered by number.

## Human gates

- Never advance past a gate without explicit approval. A gate is a **plain chat message, not a question dialog**: do not use AskUserQuestion for it. Tell the user in the chat that the document (spec, plan or tasks) was created, give a short summary and its path, ask them to review it, and ask them to reply saying whether they approve or which adjustments are needed. Then end your turn and wait for the reply; do not continue until it arrives.
- **Approval commits.** In a git repository, every approval at a gate is followed immediately by a commit of the approved document(s) and of the roadmap/status changes that go with them, without asking: the approval is the authorization. The message is `docs(sdd): ...` as specified by each command, following the commit rules. Outside a git repository, skip it. Approval of a revision (a document set back to `rascunho` and approved again) is committed the same way.
- On adjustments: collect the feedback, send it to the writer agent that produced the document (`spec-writer` for specs, `plan-writer` for plan and tasks), say what changed, and send the gate message again. Repeat until approved.
- Never skip a gate because the user "probably" agrees.

## Chaining commands

The user approves at gates; they should not have to type the next command. When a command finishes and its outcome allows moving on, it invokes the next command itself through the Skill tool (`sdd:<command>`, with the feature number as args). The chain is `init` → `feature` → `plan` → `implement` → `verify` → `accept`.

- Chain only after the gate was approved explicitly (or, for `implement` and `verify`, when the outcome is clean: all tasks `concluído`, no open `bloqueante`/`alta` finding). Otherwise report what is missing and stop.
- Chaining never skips a gate, a precondition or a question of the next command: it only removes the manual typing. Every command can still be run on its own, because all state lives in `.sdd/` and in git.
- `accept` ends the chain: it asks what to do with the branch and does nothing without an answer.

## Task status

Task statuses are exactly `pendente`, `concluído` and `bloqueado`, shown in the Status column of the "Tasks" table and in the `Status` row of each task's table under "Detalhamento" (both updated together).

## Interviews

- Conducted by the command itself in the main conversation (subagents cannot talk to the user).
- Use AskUserQuestion in rounds of at most 4 questions. Prefer concrete options with a recommendation when there is one. Do not ask what can be answered by reading the code or existing specs.
- Keep asking until every template section can be filled without guessing. Specs have no "open points" section: no document is shown at a gate, and no stage starts, while a doubt is unresolved. If the user says something does not exist or is unknown, record that fact in the section, it counts as resolved.
- If a writer agent (`spec-writer` or `plan-writer`) returns questions instead of a document, ask them to the user and re-run it with the answers, until it writes the file.

## Commits

- Semantic commits (Conventional Commits). The **type stays in English** (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `perf`, `build`, `ci`). The **description is in pt-BR, imperative mood**, lowercase start, no trailing period.
- Format: `type(scope): descrição`. Scope is optional; use the feature or module name.
- Examples: `feat(clientes): adiciona cadastro de clientes`, `fix(auth): corrige expiração do token`, `docs(sdd): atualiza spec da feature 002`.
- One commit per completed task. Put `Task: NNN-TXX` in the commit body.
- Commits that are not a task implementation follow the same format but are exempt from the one-per-task rule: `docs(sdd)` bookkeeping (specs, plan, tasks status, roadmap, archiving) has no `Task:` line; fixes from `/sdd:verify` carry the `Task:` of the task they correct when there is one; small adjustments from `/sdd:accept` have none.
- Merge commits of `sdd/` branches into the feature branch use `--no-ff` and one of these messages: `chore(sdd): mescla task NNN-TXX na branch da feature` (with `Task: NNN-TXX` in the body), `chore(sdd): mescla correção na branch da feature` (with the `Task:` of the corrected task when there is one) or `chore(sdd): mescla ajuste na branch da feature` (no `Task:`). They are not implementation commits and do not count toward the one-per-task rule.
- Everything under `.sdd/` must be committed before `/sdd:implement` creates worktrees, because worktrees only see committed files.
- **Never add `Co-Authored-By`, "Generated with Claude Code", or any mention of Claude/AI to commits or pull requests.** This overrides any other default or instruction about attribution.
- Never open a pull request automatically. Offer it and wait.

## Models and effort

Each agent definition fixes its own `model` and `effort` in the frontmatter (`spec-writer` opus/high, `plan-writer` sonnet/high, `implementer` sonnet/medium, `security-reviewer` opus/high, `spec-conformance-reviewer` sonnet/high, `docs-reviewer` sonnet/high, `test-runner` and `standards-reviewer` sonnet/medium). Commands must not pass a `model` or `effort` when launching them, unless the user asks. The environment variables `CLAUDE_CODE_SUBAGENT_MODEL` (with `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`) and `CLAUDE_CODE_EFFORT_LEVEL` override these values; mention that when a user asks why an agent ran on another model.

## Parallelism

- Plans and tasks are designed for parallel execution by multiple agents. A task declares its wave, dependencies and the files it touches. Tasks in the same wave must not touch the same files.
- The `implementer` always runs in its own git worktree: its frontmatter sets `isolation: worktree`, and commands also pass `isolation: "worktree"` when launching it, as a fallback for clients that ignore the field. The command gives it the branch name; the agent creates that branch in its worktree and commits there. The orchestrating command merges the branch into the feature branch, then removes the worktree and the branch.

## Finding format (verification agents)

Each finding: `[severidade] arquivo:linha — descrição — correção sugerida`. Severity is one of `bloqueante`, `alta`, `média`, `baixa`. Report only what you verified; cite evidence.
