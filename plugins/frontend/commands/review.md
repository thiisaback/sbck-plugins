---
description: Review generated pages for code, performance, SEO, UX and accessibility, with tools when available, and fix the findings
argument-hint: "[page numbers or names; default: every generated item not yet accepted]"
---

Review generated items and fix what is found. Follow the rules of the `frontend-workflow` skill (load it first). All user-facing text is pt-BR. Items: $ARGUMENTS

## Steps

1. **Resolve the items.** From `$ARGUMENTS`, or every `pendente` roadmap item whose spec is `aprovado` and whose files exist. **Precondition:** at least one generated item; otherwise point to `/frontend:build`.
2. **Tools (optional reinforcement).** Check `node --version`. When Node is available, ask once whether you may use `npx` to fetch the review tools temporarily (nothing is installed globally):
   - `npx --yes html-validate@8 "frontend/**/*.html"` — save the output to a temporary directory outside the project (the session scratchpad when there is one, otherwise the OS temp dir).
   - Lighthouse, only when Chrome or Chromium is found: start a static server for `frontend/` in the background, run `npx --yes lighthouse@12 <url> --only-categories=performance,seo,best-practices,accessibility --output=json --output-path=<temp>/lh-<nome>.json --chrome-flags="--headless=new" --quiet` per item, then stop the server.
   When a tool is missing, declined or fails, record it and continue; the review never blocks on tools.
3. **Run the three reviewers in parallel** (a single message with three agent calls): `code-reviewer`, `ux-reviewer`, `a11y-reviewer`. Give each the item specs, the briefing and design system paths, the tool output paths that concern it (html-validate and Lighthouse performance/SEO/best-practices for `code-reviewer`, Lighthouse accessibility for `a11y-reviewer`) and the list of unavailable tools.
4. **Consolidate** the findings into one table sorted by severity (`bloqueante`, `alta`, `média`, `baixa`) with item, origin and source reviewer. Deduplicate overlaps.
5. **Fix.** Correct every `bloqueante` and `alta` finding; ask the user whether to fix the `média` and `baixa` ones or leave them as a list.
   - Findings in an item's own files: one `page-builder` per item with `mode: fix`, the findings and the item's file list, in parallel across items.
   - Findings in shared files: a single `design-director` run with `mode: fix`, **before** the page fixes (never in parallel with them); then re-sync partial blocks if a partial changed.
   - When the right fix is to change a spec, the briefing or the design system decisions, do not decide alone: ask the user, and apply an approved change through `brief-writer` or `design-director` with the gate of the changed document.
6. **Re-review.** Re-run the tools and only the reviewers whose findings were fixed. Repeat steps 5–6 until no `bloqueante` or `alta` remains, or stop and ask the user after three rounds.
7. **Report** in pt-BR: findings fixed, remaining lower-severity findings, checks done with tools vs static, Lighthouse scores per item when available, acceptance criteria marked "Humana" that the user must check. When this is a git repository, offer to commit the fixes (`fix(frontend): ...`, one commit per item plus one for shared files); do not commit without the user's answer. Tell the user the next step is `/frontend:accept`.
