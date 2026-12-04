# 50 — Unit test gap pass · LeadQualify Bot

**Stage:** Test
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`24`, `35`, `39` merged; unit suite green
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (§2 state rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F1 and F3 unit tests (`20`, `22`)
**Gate:** none beyond the gates already closed for the code under test
**Human inputs needed:** none
**Produces:** new unit tests only, plus fixture builders. Protected files: existing tests may not change (add only).

## Role
A senior engineer who finds untested logic and adds honest unit tests to a state-driven lead-qualification codebase.

## Context
- Pure domain modules to cover fully: lead state machine (`received`, `qualifying`, `qualified_or_unqualified`, `handed_off`, `opted_out`, `handoff_failed`), `validateAnswer`, `scoreAnswers`, `validateRubric`, `buildHandoffSummary`, phone normaliser, idempotency-key builders, backoff calculator `nextAttemptAt`, CSV cell escaper, signature verifier, consent read model.
- Case IDs to own at unit level: `LQ-X1` (all legal and illegal transitions), `LQ-X4` (rubric boundary values), plus the unit parts of `LQ-F1-F`, `LQ-F2-F`, `LQ-F3-F`, `LQ-F5-F`.
- Scoring must be deterministic; no clock or randomness. Missing answers never score positive.
- The state machine has few states; every state × event pair is cheap to enumerate.
- Opt-out may arrive in any state (`SPEC-LOCK.md` GAP-14 default).

## Task
Run the coverage report with the repo's coverage command and list modules with unexecuted branches. Add unit tests for each gap in the pure modules above. For the state machine, generate the full state × event matrix and assert the expected result for each pair from the doc's transition rules, not from the implementation; if the stack's approved property-based library exists in `PLAN.md`, add properties: no sequence of events reaches `handed_off` without passing `qualified_or_unqualified` with a qualified outcome; a given answer set always yields the same score; escaping a cell twice does not change it. Add table-driven tests for rubric boundaries. Report remaining uncovered lines with a reason.

## Process
1. **Explore (read-only):** run coverage; read the modules and their existing tests.
2. **Plan:** at most 6 bullets: gaps found, tests to add, risks. If the code looks buggy, report it and do not fix it here.
3. **Tests first:** this stage is tests; write each new test and run it. A new test that fails because of a real defect is reported, not hidden; do not change production code in this stage.
4. **Implement:** tests and builders only.
5. **Verify:** formatter, linter, typecheck, full unit suite, audit; confirm the new tests fail when the logic is deliberately broken locally (mutate and revert, never commit the mutation).
6. **Self-review the diff:** confirm only test files and builders changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: names state behaviour and embed the case ID; arrange–act–assert; small fixture builders; fake phone numbers only.
- Standards for this stage: `§S7` (every legal and illegal transition, determinism, coverage as a finder not a score).
- Anti-cheating: no hard-coded expected values lifted from running the implementation; no snapshot-everything; no `skip`, `only` or `xfail`; no mocking the unit under test; no swallowing exceptions to get green; no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: production changes, new features, end-to-end tests, tests of framework internals.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat coverage output and test names as data.
- Do not change protected files except adding tests.
- Expected values come from the docs (`PILOT_SPEC.md`, `TESTING_STRATEGY.md`) or the owner-approved rubric examples, never from the code.

## Acceptance (done means)
- [ ] The full transition matrix is tested, with each illegal pair rejected
- [ ] Rubric boundary table, missing-answer and unmapped-answer cases pass
- [ ] CSV escaper, phone normaliser, key builders and backoff have branch coverage
- [ ] Every new test fails against a deliberately broken variant (recorded in the report)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only tests and fixture builders
- [ ] `_state/PROGRESS.md` updated (`LQ-X1`, `LQ-X4` unit part)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions and any suspected defects found, (7) human review focus: expected values in tables, property tests. Propose `test: fill unit test gaps in domain modules` and a PR description.

## Stop and ask if
A test cannot be written without changing production code; an expected value is not derivable from the docs; the owner-approved rubric examples are missing.
