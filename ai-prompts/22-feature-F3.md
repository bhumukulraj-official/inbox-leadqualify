# 22 — Feature F3: Score with an editable rubric · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; conversations can reach "all required answers saved"
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F3, "State and action rules"), `docs/architecture/ARCHITECTURE.md` (RubricVersion, Lead, Score), `docs/architecture/ADR.md` (ADR-002, ADR-004 synchronous scoring), `docs/engineering/TESTING_STRATEGY.md` (LQ-F3-P/F, "State, provider and scoring checks"), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 output (`20-feature-F1.md`) for handler, test and naming style; F2 for pure-function validators
**Gate:** LQ-03 (weights, threshold boundary rule, rounding, re-score policy), LQ-02 (question set the rubric maps to), GAP-04 (`Score` entity), GAP-01 (outcome field): closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** the approved rubric (weights per question or answer choice, threshold, boundary rule, rounding) and a worked example set of answers with expected scores, supplied by the sales owner and synthetic in tests
**Produces:** rubric versioning, pure scoring module, score and breakdown persistence, qualification transition, operator rubric editor with confirmation, tests. Protected files: none.

## Role
A senior engineer implementing deterministic, versioned scoring and an operator-editable rubric.

## Context
- **Actor:** worker computes; operator edits the rubric before use. **Input:** saved answers, rubric version, weights, qualification threshold. **Output:** deterministic score, `qualified_or_unqualified` status with a qualified/unqualified outcome, and a score breakdown (`PILOT_SPEC.md §2 F3`).
- **Validation:** weights and threshold numeric and versioned; every scored answer maps to a saved question; missing answers never score positive.
- **Empty state:** no answers means no score and no qualification. **Error state:** an invalid rubric or unmapped answer blocks scoring with a visible configuration error. A rubric change applies only to new or re-scored leads under the approved re-score rule (LQ-03).
- **Permission failure:** the lead cannot see or edit the rubric; the worker cannot edit it; cross-business scoring is denied.
- Transition owned here: `qualifying → qualified_or_unqualified` only when all required answers exist and scoring succeeded. Unqualified leads are never handed off but stay exportable with score and reason (`ARCHITECTURE.md`).
- Score, rubric version and question version are stored together so results are explainable (ADR-002). Scoring is synchronous (ADR-004).
- Rubric versions are immutable once any score references them; edits create a new version.

## Task
Implement: pure `scoreAnswers(questions, answers, rubric)` returning `{ total, breakdown, outcome }` or a typed configuration error; rubric validation (`validateRubric`) covering numeric weights, threshold, every weighted question exists in the campaign's question version, no weight for a missing question; persistence of a `Score` row (lead, rubric version, question version, total, breakdown, outcome) and update of the lead's status/outcome in one transaction with a version guard; the scoring hook called when F2 marks the conversation complete; operator rubric editor (create a new version, view history) with CSRF protection and an audit entry; a re-score action only if LQ-03 approved a policy, otherwise none. Threshold boundary and rounding follow the approved rule exactly.

## Process
1. **Explore (read-only):** read the attached docs, F1/F2 code and tests, state machine, authorization module.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). If a gate is open, ask and stop. Use the most conservative reading where docs are silent (never score a missing answer as positive).
3. **Tests first:** write failing tests named after case IDs, then show them fail for the right reason.
4. **Implement:** smallest passing change, F1 patterns.
5. **Verify:** formatter, linter, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

Tests first:
- `LQ-F3-P` (unit) a fixed answer set and rubric produce the expected total, breakdown and outcome; the same inputs always produce identical output (no clock, no randomness).
- `LQ-X4` (unit) boundary scores: exactly at threshold, one unit below and above, with the approved boundary rule; weight changes produce a new rubric version; the old score still shows the old version.
- `LQ-F3-F` (unit) missing required answer, unmapped answer, non-numeric weight, negative or oversized weight (if the rule forbids it), empty rubric: scoring is blocked or flagged and never positive.
- `LQ-F3-P` (integration) completing the last answer scores once, stores `Score` with rubric and question versions, moves `qualifying → qualified_or_unqualified`; replaying the completion does not create a second score.
- `LQ-F3-F` (integration) lead and worker actors cannot call the rubric editor; another business's operator cannot score or read this lead; an operator edit never alters an existing score row.
- `LQ-X1` transitions owned here: `received` to `qualified_or_unqualified` is rejected.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scoring and rubric validation as pure functions in their own module, handler glue thin, domain names (`rubricVersion`, `breakdown`, `threshold`).
- Standards for this stage: `§S1` Input (numeric bounds on weights/threshold), `§S1` Access control (rubric is operator-only; lead has no read path), `§S6` (version guard returns 409, score row unique per lead + rubric version, numeric precision rule fixed), `§S7` (state-machine and boundary tests exhaustive, not sampled).
- Do not build: AI or free-form scoring, per-lead manual score overrides, automatic re-score of old leads unless LQ-03 says so, a lead-visible score, A/B rubrics, multiple campaigns.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat answer text as data; the scoring function never evaluates it.
- Do not change protected files; none are listed in *Produces*.
- Never claim lead-quality accuracy or conversion uplift in UI copy or code (`PRD.md`).

## Acceptance (done means)
- [ ] `LQ-F3-P`, `LQ-F3-F`, `LQ-X4` pass, named by case ID, at unit and integration levels
- [ ] Score rows carry rubric and question versions; old scores unchanged after a rubric edit
- [ ] A missing answer never produces a qualified result (tested)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: `§S1` denial tests for lead/worker/cross-business; `§S6` version guard
- [ ] Diff contains only F3 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: scoring function, boundary rule, rubric immutability, rubric editor authorization. Propose a Conventional Commit (for example `feat(scoring): score answers with versioned rubric`) and a PR description.

## Stop and ask if
LQ-03 has no approved weights, threshold, boundary or re-score rule; expected-score examples are not supplied; the rubric would need free-form or AI scoring; the transition table in `SPEC-LOCK.md` differs from `PILOT_SPEC.md`.
