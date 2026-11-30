---
description: Verify an implemented feature (unit tests, security, standards, spec conformance) and review all documentation
argument-hint: "[feature number or name]"
---

Verify a feature after implementation. Follow the rules of the `sdd-workflow` skill (load it first). All user-facing text is pt-BR. Feature: $ARGUMENTS

## Steps

1. **Resolve the feature** and check out its branch `feat/NNN-nome`. **Precondition:** every task in `tasks.md` is `concluído` (none `pendente` or `bloqueado`; the legacy `[x] concluída` counts as `concluído`); otherwise stop and point to `/sdd:implement`.
2. **Run the four verifiers in parallel** (a single message with four agent calls): `test-runner`, `security-reviewer`, `standards-reviewer`, `spec-conformance-reviewer`. Give each the feature folder and the base branch for the diff (read it with `git config branch.feat/NNN-nome.sdd-base`; if it is not set, ask the user which branch is the base).
3. **Consolidate** their findings into one table sorted by severity (`bloqueante`, `alta`, `média`, `baixa`) with the source agent. Deduplicate overlaps.
4. **Fix.** Correct every `bloqueante` and `alta` finding by launching `implementer` agents (parallel when they touch different files; each launched with `isolation: "worktree"` and the name of its own branch `sdd/NNN-fix-N`, merged into `feat/NNN-nome` with `chore(sdd): mescla correção na branch da feature`, then its worktree and branch removed; commits are semantic `fix(...)`/`test(...)`, pt-BR, no co-author lines). When the right fix is to change a spec instead of the code, do not decide alone: ask the user, and apply an approved change through `spec-writer` (and `plan-writer` for the plan and tasks it affects), with the gates of the changed documents. Ask the user, too, whether to fix the `média` and `baixa` ones or leave them as a list.
5. **Re-verify.** Re-run only the verifiers whose findings were fixed. Repeat steps 4-5 until no `bloqueante` or `alta` remains, or stop and ask the user after three rounds.
6. **Documentation review.** Launch `docs-reviewer` once the code is stable. Show the user what it edited and the proposals that need a decision; apply the approved proposals (changes to requirements or acceptance criteria go through `spec-writer`, then `plan-writer` for the dependent plan and tasks, with re-approval of the changed documents). Commit documentation changes as `docs(...)`.
7. **Report** in pt-BR: tests (pass/fail), fixes made, remaining lower-severity findings, acceptance criteria pending external verification (**Externa**, for example a CI that never ran), documentation changes. Keep it short: `/sdd:accept` presents the delivery next.
8. **Next step: run it yourself.** When no `bloqueante` or `alta` finding remains open, immediately invoke `/sdd:accept NNN` through the Skill tool (skill `sdd:accept`, args `NNN`); do not ask the user to type it. If one remains (for example the user stopped after three rounds), do not chain: say what is open and stop.
