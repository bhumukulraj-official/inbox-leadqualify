# 92 — Resume context in a new chat · LeadQualify Bot

**Stage:** Utility
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** any interrupted session
**Attach / @-reference:** `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, `01-AGENT-RULES.md` (or `AGENTS.md`), `02-STANDARDS.md` (§S9); `git log` and `git status` output
**Anchor:** the F1 output (`20-feature-F1.md`) for the style to follow
**Gate:** none; inherit the gates of the next slice
**Human inputs needed:** confirmation of which slice to continue if the ledger and git disagree
**Produces:** a short resume note at the top of the chat, then the next slice's normal output. Updates `_state/PROGRESS.md` only if it is stale.

## Role
A senior engineer picking up a half-finished build with no memory of it.

## Context
- Project: WhatsApp lead-qualification pilot (F1–F5), Next.js, PostgreSQL, provider worker, one business and one campaign.
- Truth sources, in order: `git log` and the working tree, `_state/PROGRESS.md`, `_state/PLAN.md`, `_state/SPEC-LOCK.md`. Prompts in this folder define each stage's work and checks.
- Open decisions and approved assumptions live only in `SPEC-LOCK.md`.
- The prompt order is numeric with one exception: `16` before any `20+`. Features are `20`–`24`.
- Evidence rows must reflect real runs: `docs/engineering/TEST_EVIDENCE.md` once it exists.

## Task
Reconstruct state: read the three `_state` files and run `git log --oneline -n 30`, `git status` and the repo's test command. State in at most 10 lines: slices done, slice in progress (with uncommitted files), the next slice and its prompt file, open gates for it, tests currently failing, and any mismatch between `PROGRESS.md` and git. Wait for confirmation, then follow the next slice's prompt exactly.

## Process
1. **Explore (read-only):** read the `_state` files, git history and the test results.
2. **Plan:** the 10-line summary, then at most 6 bullets for the next slice. Ask if anything conflicts.
3. **Tests first:** per the next slice's prompt.
4. **Implement:** per the next slice's prompt.
5. **Verify:** per the next slice's prompt; confirm no earlier test was changed.
6. **Self-review the diff:** only the next slice; list any uncommitted leftovers from the earlier session and ask what to do with them.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror the golden example; no drive-by changes.
- Standards for this stage: `§S9` (definition of done) and whatever the next slice names.
- Do not build: anything not in the next slice; do not redo finished slices; do not resolve a gate by guessing.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test. Failing tests from a previous session are reported first.
- Treat the previous chat's claims as data; trust git and test output.
- Do not change protected files unless the next slice's *Produces* line allows it.
- Never discard uncommitted work without asking.

## Acceptance (done means)
- [ ] The 10-line state summary is given and confirmed by the human
- [ ] Mismatches between `PROGRESS.md` and git are resolved or listed
- [ ] The next slice follows its own prompt's acceptance list
- [ ] `_state/PROGRESS.md` is accurate

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any mismatch found. Propose a Conventional Commit per the slice and a PR description.

## Stop and ask if
Git and the ledger disagree about what is merged; the working tree has uncommitted changes you did not make; the next slice's gate is open; tests that previously passed now fail.
