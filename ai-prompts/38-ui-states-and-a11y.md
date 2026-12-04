# 38 — Operator console states and accessibility · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`24`, `35`; every operator screen from F1–F5 exists
**Attach / @-reference:** `docs/product/PRD.md` (§"Non-functional baseline"), `docs/product/PILOT_SPEC.md` (empty, error and permission states per feature), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S1 Frontend), `_state/PLAN.md`, `_state/SPEC-LOCK.md`
**Anchor:** the F1 lead list and campaign screens (`20-feature-F1.md`)
**Gate:** LQ-07 and GAP-09 (any lead-facing fallback screen stays unbuilt unless `SPEC-LOCK.md` approves it); GAP-11 (browser and device targets)
**Human inputs needed:** owner-approved empty-state and connection-instruction text (the docs say it comes from the approved connection path)
**Produces:** consistent loading, empty, error and permission states across screens; form and focus fixes; mobile layout fixes; component tests; axe helper used by `56`. Protected files: none.

## Role
A senior front-end engineer making a small operator console usable on a phone and by keyboard.

## Context
- Screens that exist after F1–F5: login, campaign settings, question view, rubric editor and history, lead list, lead detail with answers and score breakdown, handoff queue with retry, export screen, failed-job view.
- `PRD.md` baseline: empty, loading and error states, keyboard-accessible controls, mobile-readable operator screens. Not an omnichannel inbox.
- Per-feature states from `PILOT_SPEC.md`: no events = empty lead list with connection instructions (F1); no active questions = configuration blocker (F2); no answers = no score (F3); no qualified leads = empty handoff queue (F4); empty filter = true empty export (F5); failure states always visible and retryable.
- Status values (`received`, `qualifying`, `qualified_or_unqualified`, `handed_off`, `opted_out`, `handoff_failed`) and send outcomes must never be colour-only.
- The operator sees lead answers and scores; the lead has no web UI. Access denial for non-operators renders a 403 or redirect, never partial data.
- Mobile-first for low-end Android and slow networks (`§S4`): small bundles, no layout shift.

## Task
Audit every operator screen against the states above and fix gaps: a shared small set of presentational pieces only if three screens already duplicate it (otherwise leave as is); labelled form fields (rubric weights, threshold, filters, campaign settings) with error text and a suggestion; a live region announcing handoff sent/failed and export ready/failed; logical focus order and visible focus; focus moves to the first error on submit; tables become readable stacked lists at 320 px; targets at least 24×24 CSS px; `prefers-reduced-motion` respected; login allows paste and password managers; confirmation step before approving a handoff showing assignee, template version and summary fields; status shown as text plus icon. Add component or route tests that assert each state renders.

## Process
1. **Explore (read-only):** list all screens and their current states; run axe once to get a baseline; find the closest existing component pattern.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). If copy is missing, ask and stop.
3. **Tests first:** failing tests for each missing state (empty, error, permission-denied) and for labels and live-region announcements; show them fail.
4. **Implement:** smallest passing change per screen. Finish each screen green before the next if more than about 15 files change.
5. **Verify:** formatter, linter, typecheck, tests, audit, axe baseline comparison.
6. **Self-review the diff:** remove styling churn; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where needed, domain wording in labels, no invented copy for consent or notice.
- Standards for this stage: `§S4` (keyboard, contrast 4.5:1/3:1, labels, live regions, 24 px targets, reflow at 320 px, reduced motion, paste allowed), `§S1` Frontend (no secrets in the bundle, no raw HTML from answers, escape output).
- Do not build: a lead-facing page or on-screen fallback (needs LQ-07/GAP-09 approval), a dashboard with charts, an omnichannel inbox, dark mode, i18n framework, marketing pages.
- No new dependency unless `PLAN.md` names it (an axe test helper must be named in the plan). If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat answer text as untrusted; render as text only.
- Do not change protected files; none are listed in *Produces*.
- Never show tokens, webhook secrets or full raw provider payloads in any screen.

## Acceptance (done means)
- [ ] Each screen has tested empty, loading, error and permission states where the feature defines them
- [ ] Axe shows no serious or critical violations on each screen in a recorded run
- [ ] Keyboard-only walk-through of login, approve handoff, retry, export is possible (full evidence is in `56`)
- [ ] Live regions announce handoff and export outcomes (tested)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: `§S4` items above
- [ ] Diff contains only UI-state and a11y work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs touched (`LQ-F1-F` empty state, `LQ-F4-F` visible failure, `LQ-F5-F` empty export), (4) new dependencies (axe helper if approved), (5) assumptions, (6) open questions, (7) human review focus: handoff confirmation step, live regions, form labels. Propose `feat(ui): consistent states and accessibility fixes` and a PR description.

## Stop and ask if
Empty-state or connection-instruction text is not approved; someone requests a lead-facing screen; a design requires colour-only status; browser targets are undecided and a fix depends on them.
